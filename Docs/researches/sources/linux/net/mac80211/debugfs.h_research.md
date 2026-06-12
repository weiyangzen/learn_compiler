# Research: sources/linux/net/mac80211/debugfs.h

## Purpose
`debugfs.h` declares the PHY debugfs entry points and provides no-op stubs when mac80211 debugfs support is disabled. It is the small interface layer between general mac80211 code and `debugfs.c`.

## Important APIs/Data Structures
With `CONFIG_MAC80211_DEBUGFS`, it declares `debugfs_hw_add(struct ieee80211_local *local)` and the printf-checked `mac80211_format_buffer()`. Without debugfs, only `debugfs_hw_add()` remains as an inline empty function.

## Control Flow
There is no runtime control flow beyond the Kconfig branch. Call sites can invoke `debugfs_hw_add()` unconditionally; the compiler either emits the real implementation or an empty inline.

## Dependencies
The header includes `ieee80211_i.h` for `struct ieee80211_local` and kernel user-buffer types. It depends on `CONFIG_MAC80211_DEBUGFS` to expose the formatting helper.

## Integration Points
PHY setup code includes this header to add wiphy debugfs files. Other debugfs implementation files include it for `mac80211_format_buffer()`.

## Risks
Code outside `CONFIG_MAC80211_DEBUGFS` must not call `mac80211_format_buffer()` because the stub is not declared in disabled builds. Any new debugfs helper added here should provide either a disabled-build stub or remain used only inside debugfs-enabled compilation units.

## Test/Build Signals
Both `CONFIG_MAC80211_DEBUGFS=y` and disabled builds should compile. Disabled builds should eliminate debugfs side effects while allowing unconditional `debugfs_hw_add()` calls.
