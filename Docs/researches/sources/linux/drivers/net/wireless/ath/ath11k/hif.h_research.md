# Research: sources/linux/drivers/net/wireless/ath/ath11k/hif.h

## Purpose
`hif.h` defines the ath11k host interface abstraction. It lets shared ath11k code call bus/transport-specific operations through `struct ath11k_hif_ops` without knowing whether the device is reached through PCI, AHB, or another host interface implementation.

## Important APIs/Data Structures
`struct ath11k_hif_ops` is the key interface. It contains callbacks for 32-bit register read/write, memory read, IRQ enable/disable, start/stop, power up/down, suspend/resume, service-to-pipe mapping, MSI vector lookup, MSI address lookup, CE IRQ enable/disable, CE MSI index lookup, and coredump download.

The rest of the file provides static inline wrappers such as `ath11k_hif_start()`, `ath11k_hif_stop()`, `ath11k_hif_irq_enable()`, `ath11k_hif_power_up()`, `ath11k_hif_suspend()`, `ath11k_hif_read32()`, `ath11k_hif_write32()`, `ath11k_hif_map_service_to_pipe()`, `ath11k_get_user_msi_vector()`, `ath11k_get_msi_address()`, `ath11k_get_ce_msi_idx()`, and `ath11k_hif_coredump_download()`.

## Control Flow
Shared code calls the inline wrappers with `struct ath11k_base *ab`; the wrappers dispatch through `ab->hif.ops`. Some operations are mandatory and called directly, such as register access, start/stop, IRQ enable/disable, and service-to-pipe mapping. Optional operations return `-EOPNOTSUPP`, no-op, or a default value when the callback is absent. For example, CE MSI index defaults to the CE id if no callback is installed.

## Dependencies
The header includes `core.h` and depends on `struct ath11k_base` containing `hif.ops`. It relies on kernel error codes, `bool`, and fixed-width integer types. Implementations of the callback table live outside this file in bus-specific code.

## Integration Points
HAL code uses `ath11k_hif_read32()` and `ath11k_hif_write32()` for register programming. HTC service setup uses `ath11k_hif_map_service_to_pipe()` to bind services/endpoints to CE pipes. IRQ, power, suspend/resume, MSI, and coredump flows in core driver code are routed through this abstraction.

## Risks
Mandatory callbacks are not null-checked, so bus implementations must fully populate them before shared code runs. Optional no-op behavior can hide missing functionality if callers expected hardware support. Register access wrappers do not enforce ordering or range checks. Service-to-pipe mapping is central to HTC/CE operation, so a wrong mapping can break WMI/HTT traffic even if HTC service negotiation succeeds.

## Test/Build Signals
Build signals include all bus implementations satisfying `ath11k_hif_ops`. Runtime signals include successful power-up/start, register reads/writes during HAL setup, correct CE IRQ behavior, service-to-pipe mapping during HTC service connection, suspend/resume success, MSI setup, and coredump path availability where supported.
