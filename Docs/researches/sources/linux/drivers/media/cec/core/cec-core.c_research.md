# Research: sources/linux/drivers/media/cec/core/cec-core.c

## Purpose
This file owns CEC adapter allocation, registration, character-device creation, debugfs integration, and framework initialization/teardown.

## Important APIs/Data Structures
Exported APIs include `cec_allocate_adapter`, `cec_register_adapter`, `cec_unregister_adapter`, and `cec_delete_adapter`. It manages `struct cec_devnode`, `struct cec_adapter`, the CEC bus type, minor-number bitmap, global device number region, and optional debugfs entries. Module parameters include `debug` and `debug_phys_addr`.

## Control Flow
Framework init allocates a character-device region, creates debugfs root when available, and registers the CEC bus. `cec_allocate_adapter()` validates capabilities, initializes adapter state, file-handle lists, locks, the transmit kthread, and optional RC input device. `cec_register_adapter()` attaches the parent device, registers RC input if selected, creates the cdev/device node, stores drvdata, and creates debugfs status/error-injection files. `cec_unregister_adapter()` removes debugfs/notifier state, invalidates addresses, disables the adapter, deletes the cdev, and drops the device reference. Final release calls `cec_delete_adapter()` after the last device reference is gone.

## Dependencies
The file depends on cdev/device core APIs, kthreads, debugfs, RC core when `CONFIG_MEDIA_CEC_RC` is enabled, and internal adapter functions declared in `cec-priv.h`.

## Integration Points
All CEC hardware drivers allocate and register adapters through this file. `cec-api.c` supplies the file operations. `cec-adap.c` supplies the transmit kthread and address management called during unregister. Optional notifier cleanup is delegated to `cec-notifier.c`, and pin error-injection debugfs hooks are called through adapter ops.

## Risks
Device lifetime is split between unregister and final device release, so freeing adapters too early can race open file handles. Minor allocation is global and bounded at 256 devices. Module/built-in compatibility with RC input devices must be preserved. Debugfs error-injection parsing is driver-provided and must only be exposed when both show and parse callbacks exist.

## Test/Build Signals
Signals include creation and removal of `/dev/cecN`, correct minor reuse after release, successful module load/unload or built-in init, RC input registration when enabled, and debugfs `cec/cecN/status` plus optional `error-inj` files appearing for capable adapters.
