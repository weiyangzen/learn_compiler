# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/rf-pe.c

## Purpose
This file currently provides user-visible name strings for PE-related Wi-Fi 8 / Wi-Fi 7 SKUs. It does not define a distinct RF configuration table in this source.

## Important APIs/Data Structures
- Name strings include `iwl_killer_bn1850w2_name`, `iwl_killer_bn1850i_name`, `iwl_bn201_name`, `iwl_bn203_name`, and `iwl_be223_name`.
- The comment states that `iwl_rf_wh` and `iwl_rf_wh_160mhz` are currently just defines for FM configs, implying RF configuration reuse is handled through declarations/macros elsewhere.

## Control Flow
There is no control flow. The file contributes constants used by matching code for display names.

## Dependencies
- Includes `iwl-config.h`.
- Built for MLD through `cfg/rf-pe.o`.

## Integration Points
- Device-ID tables can use these names while associating PE SKUs with RF configs defined or aliased outside this file.
- The file sits alongside RF fragments that provide actual `struct iwl_rf_cfg` definitions for nearby generations.

## Risks
- Because this file only provides names, PCI entries must source actual RF config data from another symbol or alias; missing aliases would create unresolved references elsewhere.
- The comment about WH/FM reuse can become stale if PE gets distinct RF behavior later.
- Name-only changes are still user-visible through device identification.

## Test/Build Signals
- Build with `CONFIG_IWLMLD` should compile `cfg/rf-pe.o`.
- Link-time signal is that all PCI/device table references to PE names and RF configs resolve.
- Runtime signal is correct display name for BN1850/BN201/BN203/BE223 devices.
