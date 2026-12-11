# MCsync

A Minecraft: Java Edition launcher that keeps a group's modpacks in sync: install a pack
once, and every time you play it brings your mods and configs in line with the pack.

MCsync is made for small groups of friends who play modded Minecraft together. One of
them hosts a small MCsync server that holds the group's modpacks: the Minecraft version,
the mod loader (Fabric, Quilt, Forge or NeoForge), the mods and the config files. The
launcher installs each pack and keeps everyone's copy identical, so the whole group can
join the same server without comparing mod versions by hand.

This repository only holds the downloads. Once installed, MCsync updates itself from
here.

## Free, and staying that way

MCsync is a non-commercial hobby project. It's free, with no ads, no paid features and
no telemetry, and it will stay that way.

## Download

Get the newest version from [Releases](https://github.com/zsigsza/MCsync-releases/releases/latest):

| System | Download |
| --- | --- |
| Windows | `MCsync_…_x64-setup.exe` |
| macOS (Intel and Apple silicon) | `MCsync_…_universal.dmg` |
| Linux | `MCsync_…_amd64.AppImage` |

On Linux the AppImage is simplest: make it executable (`chmod +x`) and run it. The
`.deb` and `.rpm` work too; those ask for your password when MCsync updates itself.

## First start

MCsync isn't code-signed, so your system will warn you the first time:

- **Windows:** "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS:** "can't be opened". Right-click the app, choose **Open**, then **Open** again.

## Your Minecraft account

**Microsoft sign-in isn't available yet, so MCsync can't start Minecraft yet.** MCsync
only plays with a Microsoft account that owns Minecraft: Java Edition, and signing in
needs Mojang to approve MCsync's application for its sign-in service. That approval
hasn't been granted. Until it is, the launcher installs and syncs modpacks, but starting
the game is held back.

How it is meant to work: you sign in on Microsoft's own sign-in page, and MCsync never
sees your password. It then goes through Xbox Live to Minecraft's services, which check
that your account owns the game and give MCsync your Minecraft profile, and the game
starts with that profile.

Offline profiles (just a name, for playing without internet or on offline-mode servers)
are not a way around that. They can only be added, and only start the game, on a computer
where a Microsoft account that owns Minecraft has signed in. Test builds made by the
developer skip that check; the downloads here don't.

## Privacy

MCsync keeps your sign-in on your own computer. Your Microsoft and Minecraft tokens are
never sent to your group's MCsync server or anywhere else besides Microsoft and Mojang.

What MCsync connects to, and why:

- **Microsoft, Xbox Live and Minecraft services:** once sign-in is available, to sign you
  in, check that you own the game, and launch it.
- **Mojang's download servers:** for the game itself, and Java to run it.
- **Your group's MCsync server:** for the group's modpacks. If you make an account there,
  it's on that server, run by your group; it's separate from your Microsoft account.
- **Modrinth and CurseForge:** to find and download mods. Mods that CurseForge authors only
  allow downloading from their own page are left for you to download there.
- **Fabric, Quilt, Forge and NeoForge:** for the mod loaders.
- **Minotar:** for your player's face in the launcher, by username.
- **GitHub (this repository):** to check for updates to MCsync.

MCsync collects no analytics and sends nothing to its developer.

## Hosting for your group

Two downloads, separate from the launcher, are for whoever hosts things for the group.
Each release's notes say how to set it up.

- **[mcsync-db](https://github.com/zsigsza/MCsync-releases/releases?q=mcsync-db&expanded=true):** the
  MCsync server, which holds the group's modpacks. One person in the group runs it, and
  everyone connects to it from the launcher.
- **[mcsync-server](https://github.com/zsigsza/MCsync-releases/releases?q=mcsync-server&expanded=true):**
  keeps a Minecraft server's mods and files in step with a pack.

## Not affiliated with Mojang or Microsoft

MCsync is not an official Minecraft product. It is not approved by or associated with
Mojang or Microsoft. Minecraft is a trademark of Mojang AB.
