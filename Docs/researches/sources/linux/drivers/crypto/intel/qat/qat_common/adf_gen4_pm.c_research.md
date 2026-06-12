# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.c

## Purpose
This file handles generation-4 power-management interrupts and enablement. It negotiates idle-power policy with firmware through a host message register, tracks PM interrupt counters, and offloads IRQ work into a workqueue bottom half.

## Important APIs/Data Structures
- `struct adf_gen4_pm_data`: bundles deferred-work state, device pointer, and captured PM interrupt status.
- `send_host_msg()`: reads PM idle-support config, updates host ACK/NACK counters, writes a `PM_SET_MIN` or `PM_NO_CHANGE` host message, and polls for firmware consumption.
- `pm_bh_handler()`: deferred interrupt worker that updates PM statistics, sends idle responses, clears PM interrupt status, and unmasks the PM error source.
- `adf_gen4_handle_pm_interrupt()`: top-half filter/dispatcher for PM-originated interrupts.
- `adf_gen4_enable_pm()`: firmware/admin initialization plus interrupt enabling and debugfs data setup.

## Control Flow
`adf_gen4_handle_pm_interrupt()` first checks that PM interrupts are unmasked and actually pending in `ERRSOU2`. It masks the PM source, snapshots `ADF_GEN4_PM_INTERRUPT`, allocates `adf_gen4_pm_data`, and queues `pm_bh_handler()` to the misc workqueue. The bottom half interprets `IDLE`, `THROTTLE`, and `FW_INT` bits, optionally sends a host message to firmware on idle events, clears the PM interrupt register, unmasks the PM source, and frees the work item. `adf_gen4_enable_pm()` initializes PM through admin FW, installs debugfs state printing, clears PM interrupt status bits, enables default PM interrupt sources, and unmasks the PM source.

## Dependencies
The file depends on PM register definitions in `adf_gen4_pm.h`, admin/firmware helpers from `adf_admin.h` and `icp_qat_fw_init_admin.h`, config lookup from `adf_cfg.h`, and generic workqueue support through `adf_misc_wq_queue_work()`.

## Integration Points
It updates `accel_dev->power_management` counters and relies on a config key in `ADF_GENERAL_SEC` (`ADF_PM_IDLE_SUPPORT`) to decide whether the host agrees to minimum-power transitions. It also calls `adf_gen4_init_dev_pm_data()`, tying runtime PM to the debugfs reporting layer.

## Risks
If allocation of the deferred-work object fails in IRQ context, the interrupt is not claimed. The host-message path can return `-EBUSY` if firmware still owns the PM host register. Policy depends on a config string that may be absent or malformed, in which case the code defaults to enabling idle support.

## Test/Build Signals
The file exports both `adf_gen4_handle_pm_interrupt()` and `adf_gen4_enable_pm()`. Runtime validation appears through PM interrupt counters, successful firmware host-message handshakes, and the ability to unmask/remask the PM error source without getting stuck.
