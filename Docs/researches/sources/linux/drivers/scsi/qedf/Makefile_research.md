# Research: sources/linux/drivers/scsi/qedf/Makefile

## Purpose
This Makefile describes how to build the QLogic QEDF FCoE initiator driver object. It aggregates the main QEDF source files and conditionally adds debugfs support.

## Important APIs/Data Structures
- `obj-$(CONFIG_QEDF) := qedf.o` builds the composite driver when `CONFIG_QEDF` is enabled.
- `qedf-y` lists the always-built objects: `qedf_dbg.o`, `qedf_main.o`, `qedf_io.o`, `qedf_fip.o`, `qedf_attr.o`, `qedf_els.o`, `drv_scsi_fw_funcs.o`, and `drv_fcoe_fw_funcs.o`.
- `qedf-$(CONFIG_DEBUG_FS) += qedf_debugfs.o` conditionally includes debugfs support.

## Control Flow
There is no runtime control flow. Build flow starts with `CONFIG_QEDF`; if enabled, kbuild links all `qedf-y` objects into `qedf.o`. If `CONFIG_DEBUG_FS` is also enabled, `qedf_debugfs.o` is added to the same composite object.

## Dependencies
- Depends on the `CONFIG_QEDF` symbol declared in the sibling Kconfig file.
- Depends on all listed C files compiling against the QEDF, QED, libfc/libfcoe, and SCSI headers.
- Conditional debugfs support depends on `CONFIG_DEBUG_FS`.

## Integration Points
- Integrates `drv_scsi_fw_funcs.o` and `drv_fcoe_fw_funcs.o`, the firmware context helper files in this work item, into the full QEDF driver.
- The resulting `qedf.o` is the object consumed by the kernel's SCSI driver build.

## Risks
- Missing an object from `qedf-y` would produce unresolved symbols or disabled behavior at link/runtime.
- Adding debugfs references outside `qedf_debugfs.o` without guarding them can break builds with `CONFIG_DEBUG_FS=n`.
- Firmware helper files are linked into QEDF only through this aggregate; standalone compilation assumptions should remain minimal.

## Test/Build Signals
- `CONFIG_QEDF=m` should produce `qedf.ko`; `CONFIG_QEDF=y` should link the driver into the kernel image.
- `CONFIG_DEBUG_FS=y` should add `qedf_debugfs.o`; `CONFIG_DEBUG_FS=n` should still build without debugfs symbols.
