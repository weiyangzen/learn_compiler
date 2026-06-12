# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/cam.h

## Purpose

This header defines the public rtlwifi CAM helper interface and small constants for hardware security CAM programming. It is paired with `cam.c`.

## Important APIs/Data Structures

- `CAM_CONTENT_COUNT` defines the eight dword content words per CAM entry.
- `CFG_VALID` is the valid bit used in the CAM config word.
- `PAIRWISE_KEYIDX`, `CAM_PAIRWISE_KEY_POSITION`, and `CAM_CONFIG_NO_USEDK` define key-index conventions used by callers.
- Function declarations cover reset, add, delete, invalidate, empty, security-info reset, free-entry allocation, and station-entry deletion.

## Control Flow

- The header has no runtime logic.
- It defines the call surface for chipset modules and core code that need to reset CAM state, program a key, or manage station CAM entries.
- Constants declared here are consumed by `cam.c` to form CAM commands and config words.

## Dependencies

- Requires `struct ieee80211_hw`, integer aliases, and `BIT()` definitions from surrounding rtlwifi/kernel headers.
- The implementation depends on security and register-map definitions from `wifi.h`.

## Integration Points

- Included by `cam.c` and other rtlwifi files that call exported CAM functions.
- The API bridges mac80211 key-management events to Realtek hardware CAM register programming.
- Entry allocation helpers coordinate with `rtlpriv->sec.hwsec_cam_bitmap` and station address storage defined outside this header.

## Risks

- Constants such as `CAM_PAIRWISE_KEY_POSITION` encode hardware/key layout assumptions; changing them affects all CAM allocation callers.
- Function signatures use raw pointers and integer indexes with minimal type safety, so callers must validate MAC/key buffers and entry bounds.
- The header does not expose locking requirements for CAM bitmap updates.

## Test/Build Signals

- Build signal: all prototypes must match exported definitions in `cam.c`.
- Runtime signal: callers should be able to include this header and program/reset CAM entries without implicit declarations or symbol resolution failures.
- Behavioral signal: valid key installs should mark CAM entries usable by hardware encryption, and delete/reset paths should remove stale key material.
