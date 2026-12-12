# File name and destination guide

`configuration/applications/kitty/kittyScheme.conf` : `~/.config/kitty/kitty.conf` (optional, commented out in setup script)
`configuration/applications/micro/microScheme.micro` : `~/.config/micro/colorschemes/micro.micro`
`configuration/applications/rofi/rofiScheme.rasi` : `/usr/share/rofi/themes/rofi.rasi`
`configuration/applications/tilix/tilixSettings.dconf` : Loaded into `/com/gexperts/Tilix/` using dconf
`configuration/applications/polybar/config.ini` : `~/.config/polybar/` (optional, commented out in setup script)
`configuration/applications/polybar/scripts/` : `~/.config/polybar/scripts/` (optional, commented out in setup script)
`configuration/desktop/firefoxBookmarks.html` : No copy destination configured in the setup scripts
`configuration/desktop/vsCodeKeybindings.json` : No copy destination configured in the setup scripts
`configuration/desktop/xfce4` : `~/.config/xfce4`
`configuration/fonts/jetbrainsMonoFont.zip` : Extracted to `/usr/share/fonts/truetype/jetbrains-mono`; archive contents keep their names
`configuration/fonts/protoNerdFont.zip` : Extracted to `/usr/share/fonts/truetype/proto-nerd`; archive contents keep their names
`configuration/themes/whitesurTheme.tar.xz` : Extracted to `~/.themes`; archive contents keep their names
`wallpapers/` : Copied recursively to `~/Desktop/wallpapers/`
`.local/bin/cleanupSystem.sh` : `~/.local/bin/cleanupSystem.sh` (executable)
`.local/bin/kerberoastSync.sh` : `~/.local/bin/kerberoastSync.sh` (executable)
`.local/bin/templatesGenerator.sh` : `~/.local/bin/templatesGenerator.sh` (executable)
