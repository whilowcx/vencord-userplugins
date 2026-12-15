> [!NOTE]
> All plugins are bundled in this repository and updated for Vencord 1.15.x (needs pnpm 12: `npm i -g pnpm@12`). `vc-followUser` and `vc-serverProfilesToolbox` were fixed for the new `showToast` / `@components` APIs. ServerProfilesToolbox still has type errors (the build ignores them) and may not work.

<div align="center">

![Vencord Logo](https://github.com/D3SOX/vencord-userplugins/assets/24937357/f5c06f0e-9d8c-4cca-b990-953d675ec71d)
# D3SOX's Vencord userplugins

</div>

These are all my Vencord plugins that are not yet in the [official Vencord repository](https://vencord.dev/plugins#d3sox). Some of them have [pending PRs](https://github.com/Vendicated/Vencord/pulls/d3sox).
See the plugin repositories for screenshots

🎡 **BetterActivities**  
Shows activity icons in the member list and allows showing all activities

🔇 **BlockKrisp**  
Prevent Krisp from loading

🧑‍💻 **CustomUserCommands**  
Configure custom commands to run on users (via context menu)

🤝 **FollowUser**  
Adds a follow option in the user context menu to always be in the same VC as them

😒 **IgnoreTerms**  
Ignore Discord's new terms of service

⏩ **MediaPlaybackSpeed**  
Adds an icon to change the playback speed of media embeds

🔔 **NotifyUserChanges**  
Adds a notify option in the user context menu to get notified when a user changes voice channels or online status

👤 **ServerProfilesToolbox**  (⚠️ currently not working and untaintained)
Adds a copy/paste/reset button to the server profiles editor

🤫 **SilentTyping**  
Enhanced version of SilentTyping with the feature to disable it for specific guilds or users

🔈 **VoiceChatUtilities**  
Allows you to perform multiple actions on an entire channel (move, mute, disconnect, etc.)

# Install

If you don't know how to install userplugins in the first place please see the manual [Vencord installation guide](https://docs.vencord.dev/installing/).

Clone this repository as your Vencord `src/userplugins` folder (delete the `vc-*` folders you don't want)
```bash
cd Vencord/src
git clone https://github.com/whilowcx/vencord-userplugins userplugins
pnpm build
```

Depending on your Vencord installation method (Discord Desktop / Vesktop / Web), you may need to run additional commands to apply the changes. For the correct steps, see https://docs.vencord.dev/installing/#installing-your-custom-build

# Update

```bash
cd Vencord/src/userplugins
git pull
pnpm build
```
