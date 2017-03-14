### To Get Started

Start by reading [Installing Plugins](https://premium.wpmudev.org/manuals/wpmu-manual-2/installing-regular-plugins-on-wpmu/) section in our comprehensive [WordPress and WordPress Multisite Manual](https://premium.wpmudev.org/manuals/wpmu-manual-2/) if you are new to WordPress. The plugin is compatible with both WordPress standard installation and WordPress Multisite.

*   For a single site WordPress install, click "Activate Plugin" or
*   "Network Activate" (for Multisite, if you want to activate the plugin across all sites on the network. If not you can go to the Plugins section under each site and activate individually).

### Setting-Up the Directory Plugin

When you Activate the plugin, you will be taken to the plugin page automatically. If not, Click on "Listings" from the side bar on your WordPress Dashboard. ![Listings Dash](https://premium.wpmudev.org/wp-content/uploads/2010/11/Listings-Dash.png)
You'll be taken to a "_Getting Started_" page. Click on "_Configure Your Settings_" to setup the plugin. If you are on WordPress 3.3.1 and beyond, the plugin will be able to use its step-by-step Set-up tutorial that will guide you through the process. Yes! We are that awesome! The Settings that need to be set are categorized neatly. Lets go through all of them:

#### The General Tab

This is where you set-up some basic settings for the plugin. 
![](https://premium.wpmudev.org/wp-content/uploads/2010/11/Directory-gen-settings-numerals.png)
1. Directory Member Role  
2. Directory Status Options  
3. Redirection Options  
4. Custom Field Options  
5. Display Options  
6. Pagination Settings  
7. Notification Settings  
8. Getting Started Page

1.  _**Directory Member Role**:_ Here you can select the role which you want to be assigned to a Directory member when he signs up on your Directory site. You should make sure that if you are using multiple plugins which control the signups on your site, use the same role in all of them. You can also add a new role here and you must add the appropriate capabilities to make it work.
2.  **_Directory Status Options:_ **Specify what all options will be available to the members while they are creating a new listing. You can offer them to publish, set as pending review or save a draft. So if you do not want members to publish the listings then uncheck the Published checkbox.
3.  **_Redirection Settings -_ _Redirect URL (sign in)_**_:_ Set the URL where you want the user to be redirected to when they login. By default the user is taken to your homepage, but using the link to your listings page (YourSite.com/listings/) is a good idea, if your site is mainly a directory. _**Redirect URL (logout)**:_ Like the sign-in redirect, but this time you get to decide where to send the user when they Log out. A thank you page? Not a bad idea!
4.  **_Custom Field Options:_ **The Directory Plugin actually includes a copy of the [CustomPress plugin](https://premium.wpmudev.org/project/custompress/ "WPMU CustomPress Plugin") with which allows you to Custom Fields to work with your listings. This setting decides on how the Custom Fields should be listed on the Site. This is discussed in detail towards the end of this documentation.
5.  _**Display Options -** **Count of category:**_ Set the number of categories that you want to list when you list the categories using short code. **Count of sub-category**: Set the number of sub-categories that you want to list when you list the categories using short code. _**Empty sub-category**:_ Tick this if you don't want the empty sub-categories to show up in the list. Quite Handy.
6.  **_Pagination Settings:_ **Directory plugin supports pagination. You can define where to show it on a page and how many page links to show at one time.
7.  _**Notification Settings:**_
8.  _**Getting Started Page**:_ If you wish to see the "Getting Started Page" again, this is how you do that. It is usually shown only during the first run after the plugin install.

#### Capabilities Tab

This is where you set the capabilities of each user. By default, the admin has all capabilities. 
![Directory capability tab](https://premium.wpmudev.org/wp-content/uploads/2010/11/Directory-capability-tab.png)
To assign capabilities, just select each role, the plugin will load the previously set settings for each role. Set the ones you want and click "Save Changes". Repeat this for each role. For any custom roles which you created under General tab, you will need to define the capabilities here.

#### Payment Settings

If you plan to charge people for listings, this is where you set your price. The Directory plugin has everything you need to create a paid listing portal! [
![Directory payment settings](https://premium.wpmudev.org/wp-content/uploads/2010/11/Directory-payment-settings.png)
Using _Recurring Payments_, you can set recurring Daily/Weekly /Monthly/Yearly payments for your service, where users would pay on a subscription basis and would be able to create as many listings as they want for the duration purchased. _One-time Payments_ can be used to allow unlimited posting, for the life of the account. So the user would pay just once, then would be able to create as many listings as they want, forever after. The _Use Credits_ option provides a pay-per-post feature. Define the cost per credit, number of credits required per listing and signup credits (if you want to offer free credits for signup). Users would then be able to post by paying the required number of credits. They'll have the option of purchasing more if they run out. You can also provide _Terms of Service_, in this page. These service terms will be presented to the user when purchasing. When you are done, click "**Save Changes**" before proceeding to the next tab.

#### Payments Type Tab

Now this is where you actually decide whether you want to enable paid listings or not.
![Directory Payment types](https://premium.wpmudev.org/wp-content/uploads/2010/11/Directory-Payment-types.png)
Clicking "Free Listings" will just save the page. But when you click "Paypal", a whole lot of settings open up:

*   **PayPal API Calls URL**: Choose Sandbox while you are testing your set-up. The sandbox mode will let you actually test out if the payment system would work, without making actual payments. When you are ready and all set, come back and choose Live to start marking money!
*   **PayPal Business Email**: This is the email of the account to which you wish to receive payments to. Your account should be either a Business account or a Premier account for the gateway to work.
*   **PayPal API Credentials**: You will need some information from PayPal so that the plugin can integrate with your account and work for you. You will need API Username API Password & API Signature. Note that, these are NOT your account login username, or password. Instructions to how to get these information can be [found here](https://cms.paypal.com/us/cgi-bin/?cmd=_render-content&content_ID=developer/e_howto_api_ECAPICredentials "PayPal API Credentials").
*   **Currency**: Choose your currency from the list.

Having completed this, you are all set to make some money. Way to go!

#### Affiliate settings Tab

*   _Note:_ The Affiliate Tab will only display if you also have our Affiliates plugin installed and activated.

 ![directory affiliates](https://premium.wpmudev.org/wp-content/uploads/2010/11/directory-affiliates.png)
You can grow your directory site faster by using our [Affiliates Plugin](https://premium.wpmudev.org/project/wordpress-mu-affiliate "WPMU Affiliates Plugin"). The latest release of the affiliate plugin has an add-on for the directory plugin. Go to the "Manage Addons" Tab in the affiliate plugin and activate the Directory Add-on
![active](https://premium.wpmudev.org/wp-content/uploads/2010/11/active.png)
![affiliates tab](https://premium.wpmudev.org/wp-content/uploads/2010/11/affiliates-tab.png)
Once enabled, you can choose the following options:

*   **Affiliate payment credited for signed member (recurring payments)**: The amount that you wish to pay your affiliate promoter for recurring billings. Lets assume, Mr. Mark is your affiliate. And he sends a user, one Mr. Tony to your listing site. And Tony signs-up for a recurring plan (the one we set in the Payment Settings tab). Mark gets paid the first time Tony pays you with the amount you set in here. Note that the affiliate is NOT paid every month, only the first time, so make sure you reward him well for all the money he is bringing in! Cool, huh?
*   **Affiliate payment credited for permanent member (one-time payments)**: This is the amount that your affiliate gets paid for the one time payment plan that you have set.

Hit "Save Changes" before proceeding to the next!

#### Directory Shortcodes Tab

Shortcodes are the easiest way to integrate your plugin to your theme. Add them to a normal Post/Page in the HTML view and the shortcode will be replaced by really cool stuff when you look at the page. Like magic! The shortcodes you have for the Directory plugin:
![Directory shortcodes](https://premium.wpmudev.org/wp-content/uploads/2010/11/Directory-shortcodes.png)
**List of Categories: _[dr_list_categories]_**: Displays a list of Categories and Sub-Categories on a Post/Page. This shortcode has the optional attributes to display as a list or in a grid format. Tip: To make this shortcode working on your sidebar, insert _add_filter('widget_text', 'do_shortcode');_ into the functions.php of your theme. Now insert the shortcode into a text widget and add it to your sidebar widget. It should work! **Listings Button:_ [dr_listings_btn]_ **: Displays a link to the listings page. **Add Listing Button:_ [dr_add_listing_btn]_ :** Displays a link to the add listings page. **My Listings Button: _[dr_my_listings_btn]_ :** Displays a link to the my listings page. **Profile Button:_ [dr_profile_btn]_ :** Displays a link to the profile page. **Signin Button: _[dr_signin_btn]_ :** Displays a link to the signin page. **Signup Button: _[dr_signup_btn]_ :** Displays a link to the signup page. **Logout Button: _[dr_logout_btn]_ :** Displays a link to the logout page. Note : Attributes should be selected carefully. "|" means one OR the other. More info is available on the Shortcodes tab.

#### Final Steps

The plugin creates the following pages for you to use:

*   The Sign-up Page at: YourSite.com/signup/
*   The Sign-in Page at: YourSite.com/signin/
*   Listings Page at: YourSite.com/listings/
*   And when you have paid for the listings: An "Add New Listing" Page (as a drop down to the Listings page)

Once the plugin is configured well, you can get the signup page to work. When you are in the sandbox mode, with a developer Paypal account, you can test out the working of the plugin. When you are happy and all set, Go to Listings > Payments Type and change PayPal API Calls URL to "Live". You are ready to roll!

## Creating a Listing

A new listing can be created by visiting the Listings page on your site and clicking the "Create New Listing" button. Every user that has the capability to create a new listing will be able to access that page. Note that if you have BuddyPress active on your site, Directory will integrate with BuddyPress profiles where users can create their listings. While creating a new listing, the following details can be added:

*   Title.
*   The content of the Listing.
*   Tags and Categories.
*   Custom Fields created with included version of [CustomPress](https://premium.wpmudev.org/project/custompress/ "CustomPress"). Do not activate CustomPress separately.

## Creating User Defined Custom Fields

The Directory plugin uses our [CustomPress](https://premium.wpmudev.org/project/custompress/ "CustomPress") plugin. You can create your own custom fields and add them to your listings. **IMPORTANT:** Please do not activate CustomPress along with Directory.  Doing so will cause issues and is unnecessary as the Directory plugin already has everything you need. 
![](https://premium.wpmudev.org/wp-content/uploads/2012/04/Custom-Field.png)

*   Navigate to CustomPress > Content Types > Custom Fields Tab
*   Click "Add Custom Field"
*   Enter "Field Title", "Field Type", "Field Description" and select the "Post Type" as directory_listing
*   Click "Add Custom Field"

The custom field you just created will show up in the post editor for the Directory Plugin. Enter the value for the field there. You can create as many custom fields as you want. 
![](https://premium.wpmudev.org/wp-content/uploads/2012/04/custom-fields.png) 
Custom Fields you create are automatically integrated to the listings. You can set the style in which they show up on the **Display Custom Fields as** setting in the General Settings Tab of the Directory Plugin. The "table" layout (as shown in the screenshot) will look elegant, but its up to you! 
![](https://premium.wpmudev.org/wp-content/uploads/2012/04/listing-live.png) 
Hope you make the most of the Directory Plugin. We would love to hear from you. Discuss your suggestions, questions or feature requests [in the Forum](https://premium.wpmudev.org/forums/tags/directory/ "Directory Forum").