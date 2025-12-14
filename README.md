# GTM SHA-256 Variable Template

This repository contains a Google Tag Manager (GTM) Variable Template for calculating SHA-256 hashes.

## Description

This variable template allows you to compute the SHA-256 hash of any given input string directly within Google Tag Manager. It uses a sandboxed JavaScript implementation of the SHA-256 algorithm.

## Use Cases

The primary use case for this variable is hashing Personally Identifiable Information (PII) before sending it to third-party platforms that require hashed user data for audience matching and conversion tracking. Common examples include:

*   **Meta Conversions API (CAPI)**: Hashing email addresses, phone numbers, etc.
*   **Google Analytics 4 (GA4)**: User-provided data capabilities.
*   **Google Ads**: Enhanced Conversions.

## Installation

1.  Download the `template.tpl` file from this repository.
2.  Open your Google Tag Manager container.
3.  Go to **Templates** > **Variable Templates** and click **New**.
4.  Click the **Three dots icon** in the top right corner and select **Import**.
5.  Select the downloaded `template.tpl` file.
6.  Click **Save**.

## Usage

1.  In GTM, go to **Variables** and click **New**.
2.  Select **SHA-256 value** (or the name you saved the template as) from the **Variable Configuration** list.
3.  In the **Input value** field, enter the string or reference the variable you want to hash (e.g., `{{User Email}}`).
4.  Save the variable.

![GTM SHA-256 Variable Configuration](assets/variable-configuration.png)

Now you can use this new variable (e.g., `{{SHA-256 Email}}`) in your tags to send the hashed value.

![GTM SHA-256 Variable Preview](assets/variable-value-gtm-preview.png)

## Example

*   **Input**: `email@example.com`
*   **Output**: `2a539d6520266b56c3b0c525b9e6128858baeccb5ee9b694a2906e123c8d6dd3`

