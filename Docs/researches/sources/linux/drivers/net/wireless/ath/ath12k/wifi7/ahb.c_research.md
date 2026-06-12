# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/ahb.c

## Purpose
This file registers Wi-Fi 7 AHB platform support and provides the AHB probe hook that selects hardware revision and board-specific authentication settings.

## Important APIs and Data Structures
- `ath12k_wifi7_ahb_of_match` maps `qcom,ipq5332-wifi` and `qcom,ipq5424-wifi` compatibles to hardware revisions.
- `ath12k_wifi7_ahb_probe()` configures `struct ath12k_base` and `struct ath12k_ahb` for the matched platform.
- `ath12k_wifi7_ahb_driver` binds probe, architecture init, and deinit callbacks.
- `ath12k_wifi7_ahb_init()` and `ath12k_wifi7_ahb_exit()` register and unregister the Wi-Fi 7 AHB family driver.

## Control Flow
The AHB init function registers `ath12k_wifi7_ahb_driver` with the common AHB layer. Probe retrieves `ath12k_base` from platform driver data, reads the OF match data, sets userpd/authentication choices for IPQ5332 or IPQ5424, configures target memory mode and hardware revision, then calls `ath12k_wifi7_hw_init()`. Unsupported revisions return `-EOPNOTSUPP`.

## Dependencies
The file depends on platform device and OF matching APIs, shared AHB infrastructure from `../ahb.h`, hardware definitions from `hw.h`, Wi-Fi 7 architecture hooks from `core.h`, and debug/error logging.

## Integration Points
`core.c` calls `ath12k_wifi7_ahb_init()` and `ath12k_wifi7_ahb_exit()` during module load/unload. The common AHB layer calls the driver ops, including `ath12k_wifi7_arch_init()` and `ath12k_wifi7_arch_deinit()`, to allocate/free Wi-Fi 7 datapath state.

## Risks
Incorrect compatible data selects the wrong hardware tables. IPQ5424 currently reuses `ATH12K_IPQ5332_USERPD_ID`, so platform differences need careful validation. Probe assumes `platform_get_drvdata()` has already been initialized by the common AHB layer. Any failure after partial base configuration depends on upper-layer cleanup.

## Test and Build Signals
Build requires `CONFIG_ATH12K_AHB`. Runtime validation includes OF match binding for both compatibles, successful `ath12k_wifi7_hw_init()`, correct SCM authentication behavior, and clean unregister on module unload.
