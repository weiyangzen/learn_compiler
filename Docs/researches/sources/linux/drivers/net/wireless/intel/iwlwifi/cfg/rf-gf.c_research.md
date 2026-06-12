# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-gf.c

## Purpose
This file defines RF-side configuration and firmware metadata for GF RF combinations used by Wi-Fi 6E AX210/AX211/AX411-era devices and some newer BZ/SC combinations.

## Important APIs/Data Structures
- Firmware API bounds are fixed at 100.
- Firmware prefixes cover SO/TY/MA GF and GF4 combinations plus BZ and SC GF/GF4 module firmware names.
- `IWL_GF_NVM_VERSION` is `0x0a1d`.
- `iwl_rf_gf` enables UHB, RF-state LED mode, non-shared antenna B, VHT MU-MIMO, STBC, LDPC, 2.4/5 GHz HT40, external NVM, HE RBD count, and API min/max.
- Device names include Killer AX1675/AX1690 and Intel AX210/AX211/AX411.
- Firmware declarations use `IWL_FW_AND_PNVM()` for SO/TY/MA combinations and `MODULE_FIRMWARE()` for BZ/SC combinations.

## Control Flow
The file has no runtime control flow. Device matching selects `iwl_rf_gf`, and firmware/module metadata exposes matching `.ucode` and PNVM requirements.

## Dependencies
- Includes `iwl-config.h`; the firmware macro uses stringification through included config infrastructure.
- Built for MVM through `cfg/rf-gf.o`.

## Integration Points
- Combines with AX210/BZ/SC MAC configs depending on PCI ID.
- `IWL_FW_AND_PNVM()` indicates firmware plus PNVM artifacts for some RF/MAC combinations.
- RF capabilities influence advertised 6 GHz/UHB and HE support.

## Risks
- GF/GF4 and MAC stepping prefixes are numerous; mismapping can cause wrong firmware or PNVM lookup.
- API min/max are hard-coded to 100, while some MAC bases encode core-release max values; compatibility logic must reconcile them correctly.
- UHB exposure depends on regulatory and NVM correctness beyond this RF flag.

## Test/Build Signals
- Build with `CONFIG_IWLMVM` should compile `cfg/rf-gf.o`.
- Runtime signals include correct AX210/AX211/AX411 name mapping, firmware/PNVM requests for the selected stepping, and visible 6 GHz capability where allowed.
