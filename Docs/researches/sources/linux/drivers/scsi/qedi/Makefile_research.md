# Research: sources/linux/drivers/scsi/qedi/Makefile

## Purpose

`Makefile` defines the qedi driver compilation unit list. It maps `CONFIG_QEDI` to the `qedi.o` composite object and conditionally adds debugfs support.

## Important APIs/Data Structures

- `obj-$(CONFIG_QEDI) := qedi.o` makes qedi participate in the kernel build only when configured.
- `qedi-y` links the core objects: `qedi_main.o`, `qedi_iscsi.o`, `qedi_fw.o`, `qedi_sysfs.o`, `qedi_dbg.o`, and `qedi_fw_api.o`.
- `qedi-$(CONFIG_DEBUG_FS) += qedi_debugfs.o` adds debugfs operations only when debugfs is enabled.

## Control Flow

The build flow is purely make-driven. Kbuild resolves `qedi-y` into constituent objects, links them into `qedi.o`, and emits a module or built-in object depending on the Kconfig selection.

## Dependencies

The file depends on `CONFIG_QEDI` from `Kconfig` and on `CONFIG_DEBUG_FS` from the kernel debugfs subsystem. It assumes every listed `.o` has a corresponding source file in the same directory.

## Integration Points

- `qedi_fw.o` and `qedi_fw_api.o` are linked together, which resolves firmware task-builder calls such as `init_initiator_rw_iscsi_task`.
- `qedi_dbg.o` is always present because logging macros call those functions regardless of debugfs.
- `qedi_debugfs.o` is optional and provides the debugfs arrays declared in `qedi_gbl.h`.

## Risks

- Removing an object here can cause unresolved symbols even if individual source files still compile.
- Debugfs declarations are guarded in headers, so the conditional object needs to stay aligned with `CONFIG_DEBUG_FS`.
- The composite object order is usually not semantically important, but init/exit symbols must remain unique across all linked sources.

## Test/Build Signals

- A normal module build should produce one `qedi.o` or `qedi.ko`.
- A debugfs-enabled build should include `qedi_debugfs.o`; a debugfs-disabled build should not require `qedi_debugfs.c`.
