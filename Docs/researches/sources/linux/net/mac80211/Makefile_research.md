# Research: sources/linux/net/mac80211/Makefile

## Purpose
`Makefile` defines how the mac80211 subsystem is built as `mac80211.o`, which feature-specific objects are included under kernel configuration flags, and which supporting test and rate-control objects are linked. It is the build manifest that turns the mac80211 implementation files into the kernel module or built-in object selected by `CONFIG_MAC80211`.

## Important APIs/Data Structures
- `obj-$(CONFIG_MAC80211) += mac80211.o` exposes the aggregate object to Kbuild when mac80211 is enabled.
- `mac80211-y` lists the always-built core objects, including MLME, TX/RX, scan, key management, aggregation, airtime accounting, cfg80211 integration, and crypto helpers.
- `mac80211-$(CONFIG_MAC80211_LEDS)`, `mac80211-$(CONFIG_MAC80211_DEBUGFS)`, `mac80211-$(CONFIG_MAC80211_MESH)`, and `mac80211-$(CONFIG_PM)` gate optional feature objects.
- `rc80211_minstrel-y` and `mac80211-$(CONFIG_MAC80211_RC_MINSTREL)` compose the minstrel rate-control implementation.
- `obj-y += tests/` pulls the local KUnit/self-test subtree into the build.

## Control Flow
There is no runtime control flow. Kbuild evaluates the configuration-expanded object lists, compiles selected `.c` files, and links them into `mac80211.o`. Optional sections append objects only when their corresponding `CONFIG_*` symbols are enabled.

## Dependencies
- Depends on Kbuild's `obj-*`, `<module>-y`, and `<module>-$(CONFIG_*)` conventions.
- Depends on source files named in the object lists remaining present and compilable.
- Optional objects depend on their Kconfig symbols: LED support, debugfs, mesh, PM, and minstrel rate control.

## Integration Points
- Integrates with the top-level networking/wireless build through `CONFIG_MAC80211`.
- Pulls the crypto helpers in this work item (`aead_api.o`, `aes_cmac.o`, `aes_gmac.o`) into the core mac80211 object.
- Pulls aggregation (`agg-tx.o`, `agg-rx.o`), airtime accounting (`airtime.o`), and cfg80211 operations (`cfg.o`) into the same link unit.
- `CFLAGS_trace.o := -I$(src)` gives the generated trace translation unit access to local headers.

## Risks
- Removing or mis-gating an object can create link failures or silently drop runtime features.
- Feature objects must align with preprocessor guards in the source; build-time inclusion and compile-time references can diverge if Kconfig conditions change.
- `ccflags-y += -DDEBUG` globally enables debug compilation for this directory, which can affect assertions, logging, and code size.
- `obj-y += tests/` means test code participates in builds of this subtree; test Kconfig expectations must remain compatible with normal mac80211 builds.

## Test/Build Signals
- Primary signal is a successful kernel build with `CONFIG_MAC80211=y` or `m`.
- Matrix builds should include combinations of `CONFIG_MAC80211_DEBUGFS`, `CONFIG_MAC80211_MESH`, `CONFIG_MAC80211_LEDS`, `CONFIG_PM`, and `CONFIG_MAC80211_RC_MINSTREL`.
- Link errors identify missing objects or stale symbol references after source-file movement.
- KUnit/test subtree build failures surface through the unconditional `tests/` directory inclusion.
