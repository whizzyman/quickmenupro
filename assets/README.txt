README - Favicon Generator by WhizzyTools
----------------------------------------

Thank you for using the Favicon Generator! This ZIP file contains a complete set of favicon files generated from your uploaded image. Follow these steps to use them on your website:

1. Extract the ZIP File
   - Unzip the 'WhizzyTools-Generated-Favicons.zip' file to access the 'WhizzyTools-Generated-Favicons' folder.

2. Upload to Your Website
   - Copy the 'WhizzyTools-Generated-Favicons' folder to your website's root directory (e.g., /public_html/WhizzyTools-Generated-Favicons/) or any other location you prefer.
   - Ensure the folder path matches where you place it.

3. Add to Your HTML
   - Open the HTML file of your website and add the following lines inside the <head> section, adjusting the paths if you changed the folder location:
     <link rel="apple-touch-icon" sizes="180x180" href="/WhizzyTools-Generated-Favicons/apple-touch-icon.png">
     <link rel="icon" type="image/png" sizes="32x32" href="/WhizzyTools-Generated-Favicons/favicon-32x32.png">
     <link rel="icon" type="image/png" sizes="16x16" href="/WhizzyTools-Generated-Favicons/favicon-16x16.png">
     <link rel="icon" type="image/png" sizes="96x96" href="/WhizzyTools-Generated-Favicons/favicon-96x96.png">
     <link rel="icon" type="image/png" sizes="192x192" href="/WhizzyTools-Generated-Favicons/favicon-192x192.png">
     <link rel="icon" type="image/png" sizes="512x512" href="/WhizzyTools-Generated-Favicons/favicon-512x512.png">
     <link rel="manifest" href="/WhizzyTools-Generated-Favicons/site.webmanifest">
     <link rel="shortcut icon" href="/WhizzyTools-Generated-Favicons/favicon.ico">

4. Customize the Web App Manifest
   - Open the 'site.webmanifest' file in a text editor.
   - Edit the following fields with your website's details:
     - "name": Set to your website's full name (e.g., "My Awesome Site").
     - "short_name": Set to a short version (e.g., "My Site").
     - "theme_color": Set to your preferred theme color (e.g., "#000000" for black).
     - "background_color": Set to your preferred background color (e.g., "#ffffff" for white).
   - Save the file after editing.

5. Test Your Favicons
   - Upload your updated website files to your server.
   - Open your website in a browser and check if the favicons appear in the tab, bookmarks, and (for PWAs) the install prompt.

Notes:
- The 'web-app-manifest-192x192.png' and 'web-app-manifest-512x512.png' files are optimized for Progressive Web Apps (PWAs). Use them with the manifest for best results.
- If you uploaded an SVG, 'favicon.svg' is included as a vector version. You can reference it with <link rel="icon" type="image/svg+xml" href="/WhizzyTools-Generated-Favicons/favicon.svg">.

Enjoy your new favicons!
WhizzyTools Team - September 2025