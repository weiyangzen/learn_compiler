# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-hr.c

## Purpose
This file defines RF-side configuration and firmware metadata for HR RF combinations, covering AX101/AX200/AX201/AX203 class devices and multiple Qu/So/Ma/BZ/SC stepping combinations.

## Important APIs/Data Structures
- Firmware API bounds are fixed at 100.
- Firmware prefixes include Qu B/C, QuZ, So, Ma A/B, BZ, and SC HR variants.
- `IWL_HR_NVM_VERSION` is `0x0a1d`.
- `IWL_DEVICE_HR` enables RF-state LEDs, non-shared antenna B, VHT MU-MIMO, STBC, LDPC, dual-band HT40, HE RBD count, external NVM, and API min/max.
- RF configs are `iwl_rf_hr1` with SISO TX diversity, `iwl_rf_hr`, and `iwl_rf_hr_80mhz` with `bw_limit = 80`.
- Device-name strings include AX101, AX200, AX201, and AX203.
- `MODULE_FIRMWARE()` declares all HR stepping firmware names at API 100.

## Control Flow
There is no executable flow. Matching selects one RF config to combine with a MAC config, and firmware loader metadata advertises the expected HR firmware images.

## Dependencies
- Includes `iwl-config.h`.
- Built for MVM through `cfg/rf-hr.o`.

## Integration Points
- Combines with Qu/AX210/BZ/SC MAC configs.
- Bandwidth-limited and SISO-diversity variants let PCI/device tables model lower-capability SKUs without changing the shared HR base.
- Firmware metadata ties RF stepping to module firmware aliases.

## Risks
- `IWL_SC_A_HR_A_FW_PRE` and `IWL_SC_A_HR_B_FW_PRE` both name the same string in this file; any intended distinction is not represented in the prefix.
- 80 MHz-limited and SISO-diversity configs must be mapped to the correct SKUs.
- API 100 RF configs may combine with MAC configs using different API/core encoding rules.

## Test/Build Signals
- Build with `CONFIG_IWLMVM` should compile `cfg/rf-hr.o`.
- Runtime signals include correct firmware request for the selected HR stepping, AX200/AX201/AX101 names, and accurate bandwidth capability.
