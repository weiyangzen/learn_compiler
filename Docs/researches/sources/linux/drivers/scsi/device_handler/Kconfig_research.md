# Research: sources/linux/drivers/scsi/device_handler/Kconfig

## Purpose
This Kconfig file defines the configuration menu for SCSI device handlers, which provide device-specific multipath support. It introduces the common `SCSI_DH` gate and individual options for RDAC, HP/COMPAQ MSA, EMC CLARiiON, and generic SPC-3 ALUA handlers.

## Important APIs/Data Structures
- `menuconfig SCSI_DH` is a boolean parent option depending on `SCSI`.
- `config SCSI_DH_RDAC`, `SCSI_DH_HP_SW`, `SCSI_DH_EMC`, and `SCSI_DH_ALUA` are tristate options, allowing built-in, module, or disabled builds.
- The help text documents the hardware or protocol families associated with each handler.

## Control Flow
There is no runtime control flow. Build-time selection starts with `SCSI_DH`; if enabled, users can select any of the four handler modules. Each selected symbol is consumed by the sibling Makefile to decide which `scsi_dh_*.o` object gets built.

## Dependencies
All device-handler options depend on both `SCSI_DH` and `SCSI`. The file depends on the broader kernel Kconfig infrastructure and the SCSI subsystem menu that sources this directory.

## Integration Points
- The sibling `Makefile` maps `CONFIG_SCSI_DH_*` symbols to object files.
- The selected C modules register `struct scsi_device_handler` instances with the SCSI device-handler core.
- Multipath userspace configuration can request handlers only if these symbols are built into the kernel or available as modules.

## Risks
- If `SCSI_DH` is disabled, all individual handlers become unavailable even when hardware needs them for multipath failover.
- The options do not encode vendor/product matching policy; incorrect user selection can still attach an unsuitable handler at runtime.
- Built-in versus module choice affects boot-time root-on-multipath scenarios.

## Test/Build Signals
- Kconfig parsing should expose a "SCSI Device Handlers" menu under the SCSI configuration.
- Enabling each symbol should cause the matching object in `device_handler/Makefile` to be built.
- Module builds should produce `scsi_dh_rdac`, `scsi_dh_hp_sw`, `scsi_dh_emc`, or `scsi_dh_alua` artifacts depending on selected tristate values.
