# Research: sources/linux/drivers/firmware/qemu_fw_cfg.c

## Purpose
This driver exposes QEMU fw_cfg firmware configuration entries through `/sys/firmware/qemu_fw_cfg`. It supports platform discovery by ACPI, device tree, or command-line-created platform devices and provides raw read access to fw_cfg files, optional vmcoreinfo publishing, and by-key/by-name sysfs organization.

## Important APIs/Data Structures
Global state records whether the device is MMIO or IO port based, mapped register bases, revision, and sysfs roots. `struct fw_cfg_sysfs_entry` represents one fw_cfg file with kobject, size, selector key, name, and cache list entry. `struct fw_cfg_sysfs_attribute` wraps per-entry show methods. Important functions include `fw_cfg_read_blob()`, `fw_cfg_write_blob()`, `fw_cfg_do_platform_probe()`, `fw_cfg_register_file()`, `fw_cfg_register_dir_entries()`, and command-line parameter handlers.

## Control Flow
Module init creates the top-level firmware kobject and registers a platform driver. Probe creates `by_key` and `by_name`, maps IO/MMIO resources, selects register offsets, verifies the `QEMU` signature, reads revision, creates the `rev` attribute, reads the fw_cfg file directory, and registers each entry. Raw sysfs reads select the file key, skip to the requested offset by reading bytes, then copy data from the data register. Removal unwinds sysfs entries, top-level attributes, IO mappings, and ksets.

## Dependencies
The file depends on platform bus, ACPI/OF matching, sysfs/kobject/kset APIs, IO port/MMIO accessors, QEMU fw_cfg UAPI definitions, optional VMCORE_INFO, and optional command-line device parameters.

## Integration Points
User space consumes `/sys/firmware/qemu_fw_cfg/rev`, `by_key/<key>/raw`, and `by_name` symlinks. Crash dump infrastructure can publish vmcoreinfo through fw_cfg DMA when available. Firmware/ACPI mutual exclusion is handled with the ACPI global lock around device access.

## Risks
The driver is singleton by design and rejects a second device. Sysfs by-name creation is best effort because fw_cfg names may collide with directory or symlink names. Non-DMA reads skip offsets by byte-draining, which is simple but slow for large offsets. The command-line parser must reject malformed physical resource specifications. In this local numbered source, earlier suspected duplicate braces or gotos are not present around the inspected sections.

## Test/Build Signals
Build depends on architecture register offset support and optional `CONFIG_FW_CFG_SYSFS_CMDLINE`/`CONFIG_VMCORE_INFO`. Runtime signals include a valid `QEMU` signature, populated sysfs entries, readable raw blobs, correct revision value, successful command-line resource creation when configured, and vmcoreinfo write warnings only when fw_cfg DMA publication fails.
