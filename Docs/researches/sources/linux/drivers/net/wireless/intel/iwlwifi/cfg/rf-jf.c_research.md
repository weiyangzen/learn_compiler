# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-jf.c

## Purpose
This file defines RF-side configuration for JF RF combinations used with 9000/9260/946x/9560 class MVM devices.

## Important APIs/Data Structures
- Firmware API bounds are fixed at 77.
- Firmware prefixes cover Qu B/C JF, QuZ JF, and So JF variants.
- `IWL_JF_NVM_VERSION` is `0x0a1d`.
- DCCM and DCCM2 offsets/lengths describe Pu/Th-era debug memory ranges.
- `iwl_jf_tt_params` defines CT-kill, dynamic SMPS, TX protection, and thermal TX backoff behavior.
- `IWL_DEVICE_JF` enables DCCM ranges, thermal params, RF-state LEDs, non-shared antenna B, non-HE RBD count, VHT MU-MIMO, STBC, LDPC, dual-band HT40, external NVM, and API min/max.
- RF configs are `iwl_rf_jf` and `iwl_rf_jf_80mhz`.
- Device names cover 9260, 9461, 9462, 9560, 160 MHz variants, and Killer 1550 variants.

## Control Flow
The file contains no executable runtime logic. It contributes RF capabilities, thermal policy, firmware metadata, and names used when PCI matching builds a full device configuration.

## Dependencies
- Includes `iwl-config.h`.
- Built for MVM through `cfg/rf-jf.o`.

## Integration Points
- Pairs with 9000/9560/Qu-style MAC configs.
- Thermal parameters integrate with MVM thermal management.
- Firmware declarations expose JF stepping `.ucode` names to module firmware metadata.

## Risks
- DCCM values are noted as ignored outside Pu/Th MAC firmware due to offload; consumers must not assume they apply uniformly.
- 80 MHz and 160 MHz name/config combinations require accurate PCI mapping.
- API 77 must align with the corresponding MAC config and firmware file.

## Test/Build Signals
- Build with `CONFIG_IWLMVM` should compile `cfg/rf-jf.o`.
- Runtime signals include correct 9260/9560/946x names, firmware request for Qu/So JF prefixes, and expected VHT/HT capability including bandwidth limits.
