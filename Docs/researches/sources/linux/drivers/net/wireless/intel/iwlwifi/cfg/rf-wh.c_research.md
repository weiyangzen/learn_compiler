# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-wh.c

## Purpose
This file defines a WH non-EHT RF configuration and user-visible names for selected Wi-Fi 7 / Wi-Fi 6E devices, while documenting that the primary WH RF configs are currently aliases of FM configs elsewhere.

## Important APIs/Data Structures
- `IWL_WH_NVM_VERSION` is `0x0a1d`.
- `IWL_DEVICE_WH` enables STBC, LDPC, dual-band HT40, RF-state LEDs, non-shared antenna B, VHT MU-MIMO, UHB, EHT RBD count, external NVM, and WH NVM version/type.
- `iwl_rf_wh_non_eht` uses `IWL_DEVICE_WH` but sets `.eht_supported = false`.
- Name strings include Killer BE1775s/i and Intel BE211, BE213, and AX221.

## Control Flow
There is no executable code. Device matching selects the RF config or aliases and uses the name strings for user-visible adapter identification.

## Dependencies
- Includes `iwl-config.h`.
- Built for MLD through `cfg/rf-wh.o`.

## Integration Points
- Combines with newer MAC configs such as SC/BZ-family configs.
- `iwl_rf_wh_non_eht` models SKUs that share WH base capabilities but should not advertise EHT.
- Name strings integrate with PCI ID tables.

## Risks
- The file comment says main WH configs are aliases for FM ones; actual config ownership is split across files.
- Disabling EHT for `iwl_rf_wh_non_eht` must be mapped only to non-EHT SKUs.
- UHB and bandwidth capabilities depend on external regulatory/NVM handling beyond this static config.

## Test/Build Signals
- Build with `CONFIG_IWLMLD` should compile `cfg/rf-wh.o`.
- Runtime signals include correct BE211/BE213/AX221 name mapping and non-EHT capability exposure for the non-EHT config.
