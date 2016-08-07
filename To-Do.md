# Project Goals (aka the To-Do List)

This page covers the various goals and ideas this "reboot" of OpenSerene hopes to achieve. These are separated into *Primary Goals*, which are significant aims that cover the entire project and can be somewhat abstract, and *Secondary Goals*, which are more specific and describe changes/additions to be made to individual components of OpenSerene.

### Primary Goals
* Move underlying paradigm from basic imperative/procedural programming to class-based OOP that better facilitates portability and extensibility.
* Implement support for different database platforms beyond MySQL.
* Implement a more robust theming engine that enables a more dynamic approach so OpenSerene works around the desired appearance rather than the less flexible method being used now that requires a design to work around OpenSerene.
* Implement stronger security measures so users can feel secure in their decision to adopt OpenSerene.

### Secondary Goals
* Renovate the installation procedure to be more secure and require less file editing by the user.
    * Users performing the install should be able to provide database information via a web form as opposed to editing variables in the configuration file.
    * The installer should only work successfully once, so leaving the installer on the server doesn't open up the possibility that a user can overwrite an established install with the initial install data. There should, however, be a way for a user to wipe the slate clean given they have the user permissions, but this should be done outside of the installer as part of the administration panel.
* Replace TinyMCE with something more modern and less bloated so users can use a rich text editor without having to juggle the unnecessarily vast number of files that make up TinyMCE.
* Replace the current default theme with one that doesn't look like I made it in 2005 (like I did).
* Implement a proper modern session management controller, i.e. automatic session expiration, multiple login restrictions, etc.