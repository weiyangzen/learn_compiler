# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-fm.c

## Purpose
This file defines RF-side configuration and firmware declarations for FM RF combinations used with newer BZ/GL/SC-generation Wi-Fi 7 devices, including 320 MHz and 160 MHz variants and user-visible Intel/Killer names.

## Important APIs/Data Structures
- Firmware prefixes include BZ A0 FM B/C, BZ A0 FM4 B, GL B0 FM B, and GL C0 FM C.
- `IWL_FM_NVM_VERSION` is `0x0a1d`.
- `IWL_DEVICE_FM` enables STBC, LDPC, 2.4/5 GHz HT40, RF-state LED mode, non-shared antenna B, VHT MU-MIMO, UHB, EHT, EHT RBD count, external NVM, and the FM NVM version.
- RF configs are `iwl_rf_fm` and `iwl_rf_fm_160mhz`, with the latter applying `bw_limit = 160`.
- Device-name strings cover BE1750, BE1790, BE201, BE200, BE202, and BE401 variants.
- `IWL_CORE_FW()` declares five core-release firmware prefixes using `IWL_BZ_UCODE_CORE_MAX`.

## Control Flow
There is no executable logic. Matching code pairs these RF configs and names with MAC configs; firmware loading uses the declared prefixes and core-release maximum.

## Dependencies
- Includes `iwl-config.h`.
- Built for MLD via `cfg/rf-fm.o` and referenced by newer MAC families.

## Integration Points
- Combines with BZ/GL/SC MAC configs to form full PCI device configurations.
- EHT/UHB/RBD settings feed capability advertisement and RX buffer descriptor sizing.
- Firmware declarations integrate with module metadata for multiple MAC/RF stepping combinations.

## Risks
- `iwl_rf_fm_160mhz` must be used only for 160 MHz-limited SKUs; default FM advertises broader capability.
- Firmware prefixes encode MAC and RF stepping; wrong mapping will request an unavailable or incompatible `.ucode`.
- EHT and UHB flags must match regulatory/NVM/firmware support.

## Test/Build Signals
- Build with `CONFIG_IWLMLD` should compile `cfg/rf-fm.o`.
- Runtime signals include correct BE200/BE201/BE401 name mapping, firmware request by stepping prefix, and correct 160/320 MHz capability exposure.
