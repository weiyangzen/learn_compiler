# Research: sources/linux/drivers/scsi/esas2r/Kconfig

## Purpose

`Kconfig` declares the build-time configuration option for the ATTO ExpressSAS RAID adapter driver. It makes the ESAS2R driver selectable as a tristate kernel feature and documents that the driver supports ATTO ExpressSAS R6xx SAS/SATA RAID controllers.

## Important APIs/data structures

- `config SCSI_ESAS2R` is the single Kconfig symbol exported by this file.
- The symbol is `tristate`, so the driver can be disabled, built into the kernel, or built as a module.
- The prompt is `ATTO Technology's ExpressSAS RAID adapter driver`.
- `depends on PCI && SCSI` expresses the required kernel subsystems.
- The help text identifies the supported hardware family.

## Control flow

Kconfig control flow is declarative. When both `PCI` and `SCSI` are enabled, the menu system can expose `SCSI_ESAS2R`. The user or defconfig can select `n`, `m`, or `y`; that value becomes `CONFIG_SCSI_ESAS2R` and drives the corresponding Makefile object selection.

If either dependency is unavailable, the option is not selectable and the ESAS2R objects are not built through the normal driver Makefile path.

## Dependencies

This option depends directly on the generic PCI subsystem and the SCSI subsystem. There are no additional `select`, `imply`, default, or nested dependency clauses in this file.

The file depends indirectly on the SCSI driver Kconfig hierarchy including it from the parent directory, but this source file itself only defines the ESAS2R option.

## Integration points

The symbol integrates with `sources/linux/drivers/scsi/esas2r/Makefile`, where `obj-$(CONFIG_SCSI_ESAS2R) += esas2r.o` includes or omits the driver object.

It also integrates with kernel configuration tooling, defconfig fragments, distribution kernel configs, and module packaging. When set to `m`, the resulting driver is expected to be built as a loadable module from the ESAS2R object list.

## Risks

The dependency expression is minimal. If the driver requires other subsystems in practice, missing dependencies would appear as build failures only for certain configurations.

Because the prompt is hardware-specific and the help text is short, users may not see detailed PCI IDs or controller variants from Kconfig alone.

Changing the symbol name would break existing configs and the Makefile linkage unless all references are updated together.

## Test/build signals

Build validation should check all three tristate states where practical: `CONFIG_SCSI_ESAS2R=n` omits the driver, `m` builds a module, and `y` links it into the kernel image.

Important signals are Kconfig dependency resolution with `PCI` or `SCSI` disabled, successful object selection in the ESAS2R Makefile when enabled, and absence of unresolved symbols in module or built-in builds.
