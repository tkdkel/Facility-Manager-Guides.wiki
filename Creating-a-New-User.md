## Where to Start
In order to create a user, you will need access to the server. You can do this through Remote Desktop:
1. On any of the PCs (manager PC should work - will update once I know), pull up the search bar and look up "Remote Desktop". This should show up:

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/c1140c96-7176-4de1-83a3-04f1f5349b2d)

2. Click on the app. It will bring up a window that looks like this:

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/e663bea4-644c-4fd1-94bf-e1eb259fb72f)

3. In the "Computer" box, enter `216.93.156.201`. This is the IP to the server.

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/1b869497-60c9-4921-abb1-e460f175bb81)

4. Click on "Connect", which should bring up a window for you to enter a username and password. Use the facility manager credentials provided to you (message one of the admins if you can't remember the password) to log in.

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/d43288c4-e84c-497d-ab36-6f2f914fc90d)

5. Once the server logs you in, see if the Server Manager is already open. It will look similar to the screenshot below. If not, search for it in the startup menu and open it.
    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/82da1acf-25d9-42a3-a9f8-97a706c56988)

6. On the top right of the Server Manager, there should be a dropdown called 'Tools'. Click on this and select Active Directory Users and Computers. 

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/a9c70946-484f-4400-8ada-a18e33275919)

7. You should see a folder on the left called 'Users'. Right-click it and go to 'New' -> 'User'.

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/0702509e-d948-41e6-a6dc-d02ba1ce081e)

8. Have the user enter their first and last name into the boxes. In the 'User logon' section, set their username to be firstname.lastname. Then click 'Next'.
9. Set the password to the default password you were given and make sure that the box that says 'User must change password at next logon' is checked. This is important for letting them set their own password.

    ![image](https://github.com/tkdkel/Facility-Manager-Guides/assets/71239751/7315e324-5551-465c-be04-3403e20c7d44)

Once you hit 'Next' and then 'Finish', the account should be created and ready to go.