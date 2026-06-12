# Research: sources/linux/drivers/scsi/isci/Makefile

## Purpose

`isci/Makefile` describes how the Intel C600 SAS controller low-level driver is built by Kbuild. It ties `CONFIG_SCSI_ISCI` to the `isci.o` module/object and lists the component objects that make up the driver.

## Important APIs and Data Structures

The important Kbuild variables are `obj-$(CONFIG_SCSI_ISCI)` and `isci-objs`. `obj-$(CONFIG_SCSI_ISCI) += isci.o` makes the driver conditional on the SCSI ISCI configuration symbol. `isci-objs` aggregates `init.o`, `phy.o`, `request.o`, `remote_device.o`, `port.o`, `host.o`, `task.o`, `probe_roms.o`, `remote_node_context.o`, `remote_node_table.o`, `unsolicited_frame_control.o`, and `port_config.o`.

## Control Flow

There is no runtime control flow in this file. Build-time control flow is simple: when `CONFIG_SCSI_ISCI` is enabled as built-in or module, Kbuild links all objects named in `isci-objs` into the final `isci.o`. The order places `init.o` first, but all listed objects participate in the same linked driver.

## Dependencies

This file depends on the kernel Kbuild system and the existence of every listed `.c` translation unit in the same directory. It also depends on `CONFIG_SCSI_ISCI` being defined by the surrounding Kconfig files.

## Integration Points

The Makefile is the integration point between the ISCI source directory and the Linux SCSI build. It ensures module entry/exit code from `init.o` is linked together with host, PHY, request, port, task-management, firmware-parameter, remote-node, unsolicited-frame, and port-configuration support.

## Risks

Adding, removing, or renaming an ISCI source file without updating `isci-objs` will produce missing-symbol or missing-object build failures. Conversely, leaving an object in the list after code removal will break the build even if no C source includes it directly.

Because this file builds one composite object, duplicate global symbols across component files are link-time risks. Optional code must be guarded inside the source files or by additional Kbuild conditionals if new configuration splits are introduced.

## Test and Build Signals

The primary signal is a successful kernel build with `CONFIG_SCSI_ISCI=y` or `m`. Useful negative tests are disabling `CONFIG_SCSI_ISCI`, which should omit `isci.o`, and enabling it, which should compile and link every listed component into the driver without unresolved symbols.
