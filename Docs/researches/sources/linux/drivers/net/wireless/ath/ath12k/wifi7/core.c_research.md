# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/core.c

## Purpose
This file provides the Wi-Fi 7 module entry/exit flow and architecture initialization hooks for per-device datapath allocation.

## Important APIs and Data Structures
- `ath12k_wifi7_arch_init()` allocates `struct ath12k_dp` and stores it in `ab->dp`.
- `ath12k_wifi7_arch_deinit()` frees `ab->dp`.
- `ath12k_wifi7_init()` initializes AHB and PCI bus support.
- `ath12k_wifi7_exit()` unregisters initialized buses.
- Static `ahb_err` and `pci_err` remember which bus initializations succeeded.

## Control Flow
Architecture init allocates Wi-Fi 7 datapath state through `ath12k_wifi7_dp_device_alloc()` and fails with `-EINVAL` if allocation fails. Module init attempts AHB first and PCI second, warning on individual failures. It returns failure only if both bus initializations fail. Module exit unregisters only the bus paths whose init did not fail.

## Dependencies
The file depends on Wi-Fi 7 AHB and PCI init/exit functions, datapath allocation from `dp.c`, common ath12k debug logging, and kernel module macros.

## Integration Points
Bus-specific drivers call `ath12k_wifi7_arch_init()` and `ath12k_wifi7_arch_deinit()` through driver ops. The kernel module loader calls `ath12k_wifi7_init()` and `ath12k_wifi7_exit()`.

## Risks
Returning success when one bus succeeds and one fails is intentional for multi-bus builds, but logs are the only signal for the failed bus. `ath12k_wifi7_arch_deinit()` assumes `ab->dp` is either valid or safely freeable. Allocation failure maps to `-EINVAL`, which is less precise than `-ENOMEM`.

## Test and Build Signals
Build should resolve both AHB and PCI symbols or stubs. Runtime tests should cover PCI-only, AHB-only, both-present, and both-fail init paths, plus allocation failure injection for `ath12k_wifi7_dp_device_alloc()`.
