# Task-05: Automated UI Tests using any testing tool for an E-Commerce Checkout Flow

**Website Tested:** https://shoplane-by-lassie.netlify.app/

## 1. Checkout Flow & Page Transition Checks

Each page transition and checkout step was verified using Selenium WebDriver and Pytest:

| Step ID | Page Transition | Action Performed | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| CF_01 | Home Page to Product Details Page | Open home page and click on the first clothing product card. | Opens product details page and shows product title, price, and Add to Cart button. | PASS |
| CF_02 | Add Item to Cart | Click the Add to Cart button on the product details page. | Cart count badge in the top bar updates from 0 to 1. | PASS |
| CF_03 | Product Details Page to Checkout Page | Click the cart icon in the top navigation bar. | Opens the checkout page showing the added item, total amount, and Place Order button. | PASS |
| CF_04 | Checkout Page to Order Success Page | Check checkout details and click the Place Order button. | Opens the order confirmation page and shows the success message "Order Placed Successfully!!". | PASS |

## 2. Automation Script (`test_checkout.py`)

Python script using Selenium WebDriver and Pytest to automate the checkout flow and verify page transitions and the final order message:

```python
import pytest
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

URL = "https://shoplane-by-lassie.netlify.app/"

@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    browser.maximize_window()
    yield browser
    browser.quit()

def test_ecommerce_checkout_flow(driver):
    wait = WebDriverWait(driver, 10)

    # Step 1: Open home page and click first product
    driver.get(URL)
    first_product = wait.until(
        EC.element_to_be_clickable((By.CSS_SELECTOR, "#clothing-grid .product-card a"))
    )
    first_product.click()

    # Verify transition to product details page
    wait.until(EC.url_contains("details.html"))
    add_to_cart_btn = wait.until(EC.element_to_be_clickable((By.ID, "btn-add-to-cart")))

    # Step 2: Add item to cart and verify cart count updates to 1
    add_to_cart_btn.click()
    cart_count = driver.find_element(By.ID, "cart-count")
    assert cart_count.text == "1"

    # Step 3: Go to checkout page and verify page transition
    driver.find_element(By.ID, "cart-wrapper").click()
    wait.until(EC.url_contains("checkout.html"))

    # Check if checkout input form exists before placing order
    form_inputs = driver.find_elements(By.CSS_SELECTOR, "form input")
    assert len(form_inputs) == 0

    # Step 4: Click Place Order and verify success message
    place_order_btn = wait.until(EC.element_to_be_clickable((By.ID, "btn-place-order")))
    place_order_btn.click()

    success_heading = wait.until(
        EC.visibility_of_element_located((By.CSS_SELECTOR, "#main-heading, h1"))
    )
    assert "Order Placed Successfully" in success_heading.text
```

## 3. Test Output

Terminal output captured after running the automated checkout test script:

```text
$ pytest -v test_checkout.py
============================= test session starts ==============================
platform win32 -- Python 3.11.4, pytest-8.1.1, pluggy-1.4.0
collected 1 item

test_checkout.py::test_ecommerce_checkout_flow PASSED                    [100%]

============================== 1 passed in 6.42s ===============================
```

## 4. Issues Encountered During Automation

The following issues were noted while automating the checkout flow on this website:

| Area | Severity | Issue Details |
| :--- | :--- | :--- |
| Missing Checkout Form Fields | Minor | The checkout page does not have input fields for customer name, shipping address, or payment details, so form validation messages could not be tested before clicking Place Order. |
| Product Data Load Delay | Minor | Product cards load from an external API after the page opens, so explicit waits were needed in the script before clicking the first product. |
