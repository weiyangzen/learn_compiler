# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp.h

## Purpose
This header declares Wi-Fi 7 datapath object allocation and free helpers.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_device_alloc(struct ath12k_base *ab)` creates a Wi-Fi 7 `struct ath12k_dp`.
- `ath12k_wifi7_dp_device_free(struct ath12k_dp *dp)` destroys it.
- Forward declarations cover `struct ath12k_base`, `struct ath12k_dp`, and `enum dp_monitor_mode`.

## Control Flow
There is no runtime control flow in the header.

## Dependencies
The header includes shared datapath common definitions and Wi-Fi 7 hardware definitions. Its prototypes are implemented in `dp.c`.

## Integration Points
Wi-Fi 7 core architecture initialization calls these helpers to attach datapath state to `ath12k_base`.

## Risks
The header is intentionally narrow, so callers cannot configure datapath internals directly. Allocation failure handling is entirely the caller's responsibility.

## Test and Build Signals
Successful link of `core.c` against `dp.c` validates the declarations. Probe and remove tests validate allocation and release pairing.
