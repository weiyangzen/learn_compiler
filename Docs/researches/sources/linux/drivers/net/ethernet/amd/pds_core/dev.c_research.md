# Research: sources/linux/drivers/net/ethernet/amd/pds_core/dev.c

## Purpose
`dev.c` implements direct device-command handling and low-level device initialization for `pds_core`. It maps firmware status codes to Linux errors, checks firmware liveness, sends synchronous device commands through BAR0 command registers, identifies the device, records device information, and allocates MSI-X vectors.

## Important APIs/Data Structures
Public APIs include `pdsc_err_to_errno()`, `pdsc_is_fw_running()`, `pdsc_is_fw_good()`, `pdsc_devcmd_locked()`, `pdsc_devcmd()`, `pdsc_devcmd_init()`, `pdsc_devcmd_reset()`, `pdsc_dev_init()`, and `pdsc_dev_uninit()`. Important data structures are `struct pdsc`, `struct pdsc_devinfo`, `struct pds_core_drv_identity`, `struct pds_core_dev_identity`, `union pds_core_dev_cmd`, and `union pds_core_dev_comp`.

## Control Flow
Firmware checks read `info_regs->fw_status` and `fw_heartbeat`, cache them in `pdsc`, and consider firmware usable only when the running bit is set and the status is not the bad-PCI read value. `pdsc_is_fw_good()` additionally requires the generation bits to match `pdsc->fw_generation`.

Device commands are written to `cmd_regs->cmd`, followed by clearing `done` and ringing the command doorbell. `pdsc_devcmd_wait()` loops until firmware stops, command completion appears, or timeout expires. It cleans command registers on failure and maps completion status to errno. `pdsc_devcmd()` serializes this path with `devcmd_lock`; `pdsc_devcmd_locked()` is used by callers that already need protected access to `cmd_regs->data`.

`pdsc_dev_init()` reads static devinfo, sets the default command timeout, resets the device if firmware is running, identifies the device by writing driver identity into command data space, adds debugfs identity, allocates interrupt metadata, and requests an exact number of MSI-X vectors bounded by firmware `nintrs` and online CPUs. `pdsc_dev_uninit()` frees registered interrupts, metadata, and IRQ vectors.

## Dependencies
The file depends on BAR mappings installed by `main.c`, locks initialized by `main.c`, debugfs helpers, PCI MSI-X APIs, `utsname()` for driver identity, and PDS firmware command/status definitions from `core.h` includes.

## Integration Points
`core.c` calls `pdsc_dev_init()` before core queue setup and `pdsc_dev_uninit()` during teardown. `fw.c` uses locked and unlocked devcmd helpers for firmware download/install/activate. `devlink.c` uses devcmds to fetch firmware slot information. Health handling in `core.c` depends on `pdsc_is_fw_good()` and queued health work from devcmd failures.

## Risks
Command register access is single-lane and must stay serialized by `devcmd_lock`, especially when using the shared data area. Firmware status reads also double as PCI health probes; bad reads can trigger recovery. Timeout handling cleans registers but cannot guarantee the device will not later complete the abandoned command. Interrupt allocation requires exact vector count; partial allocation is treated as failure.

## Test/Build Signals
Build signals include successful use of PDS command union fields and PCI IRQ APIs. Runtime signals are successful device identify logs, populated `dev_ident`, allocated MSI-X vectors, debugfs identity values, devcmd timeouts being absent in normal probe, and health work scheduled on `-ENXIO` or timeout failures.
