# Research: sources/linux/drivers/net/wireless/silabs/wfx/key.h

## Purpose
`key.h` declares the WFX mac80211 key-management callback.

## Important APIs/Data Structures
It declares `wfx_set_key()` with mac80211 `set_key_cmd`, VIF, station, and key configuration arguments.

## Control Flow
mac80211 invokes this callback for key installation and disablement; the implementation serializes through the driver configuration mutex and sends HIF key commands.

## Dependencies
It includes `net/mac80211.h` and forward-declares WFX structures.

## Integration Points
`main.c` assigns `wfx_set_key` into `ieee80211_ops`, and `key.c` implements it.

## Risks
The callback requires a valid WFX VIF private area; callers outside mac80211 lifecycle would be unsafe.

## Test/Build Signals
Signals include successful `ieee80211_ops` compilation and encrypted association tests.
