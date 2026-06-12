# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sysfs.c

## Purpose
This file exposes qlcnic diagnostic, configuration, flash, and hardware-monitoring interfaces through sysfs. It handles bridged mode, diagnostic mode, beacon/LED control, raw CRB and memory access in diagnostic mode, NPAR and eswitch configuration, port mirroring, port/eswitch statistics, PCI function reporting, 83xx flash access, and optional hwmon temperature reporting.

## Important APIs and Data Structures
- Device attributes: `bridged_mode`, `diag_mode`, and `beacon`.
- Binary attributes: `crb`, `mem`, `npar_config`, `pci_config`, `port_stats`, `esw_stats`, `esw_config`, `pm_config`, and 83xx-only `flash`.
- Entry management functions: `qlcnic_create_sysfs_entries()`, `qlcnic_remove_sysfs_entries()`, `qlcnic_82xx_add_sysfs()`, `qlcnic_82xx_remove_sysfs()`, `qlcnic_83xx_add_sysfs()`, and `qlcnic_83xx_remove_sysfs()`.
- Validation helpers include `qlcnic_sysfs_validate_crb()`, `qlcnic_sysfs_validate_mem()`, `validate_pm_config()`, `validate_esw_config()`, `validate_npar_config()`, and `qlcnic_is_valid_nic_func()`.
- Flash helpers include `qlcnic_83xx_sysfs_flash_read_handler()`, `qlcnic_83xx_sysfs_flash_bulk_write()`, `qlcnic_83xx_sysfs_flash_write()`, and `qlcnic_83xx_sysfs_flash_write_handler()`.

## Control Flow
Common sysfs creation adds bridged mode only when firmware advertises bridge capability. Diagnostic entries are layered by privilege: port stats are always attempted, non-privileged functions stop there, privileged functions add diag mode and raw CRB/mem access, maintenance mode skips the higher-level config files, eswitch-disabled adapters skip eswitch controls, and only management functions get NPAR, port mirroring, and eswitch stats controls. 83xx adapters add a flash binary file on top of diagnostic entries. Read/write handlers validate sizes, offsets, op modes, function ids, VLAN/rate bounds, and chip generation before issuing qlcnic firmware or register operations.

## Dependencies
The file depends on qlcnic core headers, qlcnic hardware helpers, Linux sysfs and bin_attribute APIs, DMA and byte-swapping helpers, RTNL locking, optional hwmon APIs under `CONFIG_QLCNIC_HWMON`, and firmware mailbox functions for NIC info, eswitch config, stats, flash operations, LED state, and port mirroring.

## Integration Points
The sysfs attributes are registered against `adapter->pdev->dev`, so probe/remove paths call the chip-specific add/remove functions. Diagnostic mode gates raw CRB and memory binary access. Beacon control integrates with LED test resource allocation and chip-specific LED configuration. NPAR, eswitch, and PM binary interfaces operate on `adapter->npars[]` and firmware NIC/eswitch state. Hwmon registration reports ASIC temperature for PF devices and skips SR-IOV VFs.

## Risks
Raw `crb`, `mem`, and `flash` attributes are powerful and must remain gated by diagnostic mode, privilege, and chip checks. Several binary interfaces accept arrays of packed structures from user space and rely on exact size multiples plus `qlcnic_swap32_buffer()` conversions. Flash write mode is held in a static local variable in the write handler, so concurrent users could interfere with the mode sequence. Beacon paths must handle reset races and resource allocation cleanup, especially on 82xx when the device is down.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_QLCNIC_HWMON`. Runtime signals include sysfs files appearing only for the correct chip/op-mode/capability combinations, invalid raw access rejected outside diagnostic mode, beacon writes changing LED state and clearing `__QLCNIC_LED_ENABLE`, NPAR/eswitch binary reads returning correctly sized structures, 83xx flash reads/writes respecting lock/unlock paths, and hwmon `temp1_input` reporting millidegrees Celsius for non-VF devices.
