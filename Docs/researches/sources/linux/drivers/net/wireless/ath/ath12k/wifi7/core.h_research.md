# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/core.h

## Purpose
This header declares Wi-Fi 7 architecture init and deinit hooks used by bus drivers.

## Important APIs and Data Structures
- `ath12k_wifi7_arch_init(struct ath12k_base *ab)` allocates Wi-Fi 7 architecture resources.
- `ath12k_wifi7_arch_deinit(struct ath12k_base *ab)` releases them.

## Control Flow
There is no runtime control flow in the header.

## Dependencies
The prototypes depend on `struct ath12k_base` being known to translation units that include the header. The implementation is in `core.c`.

## Integration Points
AHB and PCI driver ops refer to these functions so bus setup can attach Wi-Fi 7 datapath operations to a common `ath12k_base`.

## Risks
The header does not provide stubs, so all builds that include Wi-Fi 7 bus files must link `core.c`. Signature drift between bus ops and these prototypes would break compilation.

## Test and Build Signals
Successful Wi-Fi 7 module link confirms the declarations and definitions match. Device probe/teardown validates the hooks are called in balanced pairs.
