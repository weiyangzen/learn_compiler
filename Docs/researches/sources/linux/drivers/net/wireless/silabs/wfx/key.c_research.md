# Research: sources/linux/drivers/net/wireless/silabs/wfx/key.c

## Purpose
`key.c` translates mac80211 key install/remove callbacks into WF200 firmware key table operations.

## Important APIs/Data Structures
The public API is `wfx_set_key()`. Internal helpers allocate/free firmware key slots from `wdev->key_map` and fill WEP, TKIP, CCMP/AES, WAPI/SMS4, and AES-CMAC/IGTK HIF key structures.

## Control Flow
On `SET_KEY`, `wfx_add_key()` allocates a slot, obtains RX sequence state, selects the appropriate HIF key union by cipher and pairwise/group status, sends `wfx_hif_add_key()`, sets mac80211 IV/tailroom flags and `hw_key_idx`, or frees the slot on failure. On `DISABLE_KEY`, it frees the slot and sends `wfx_hif_remove_key()`.

## Dependencies
It depends on mac80211 key structures, Ethernet helpers, WFX core state, HIF key ABI, and MIB/HIF TX APIs.

## Integration Points
Registered as `.set_key` in `wfx_ops`, connecting mac80211 security configuration to firmware offload.

## Risks
Cipher-specific key byte layout and MIC key direction are easy to get wrong. Slot bitmap updates must stay consistent with firmware add/remove success. Unsupported ciphers return `-EOPNOTSUPP`.

## Test/Build Signals
Signals include association with open, WEP, TKIP, CCMP, and PMF networks where supported; key add/remove confirmations; and no key slot leaks after disconnect.
