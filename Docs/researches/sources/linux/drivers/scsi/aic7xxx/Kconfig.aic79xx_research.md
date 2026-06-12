# Research: sources/linux/drivers/scsi/aic7xxx/Kconfig.aic79xx

## Purpose
`Kconfig.aic79xx` exposes build-time configuration for the Adaptec AIC79xx Ultra320 PCI-X SCSI driver. It selects the base driver, queue depth policy, reset delay, optional firmware regeneration, debug compilation, debug mask, and diagnostic register pretty-print support.

## Important APIs/Data Structures
- `config SCSI_AIC79XX` is the main tristate driver option. It depends on `PCI`, `HAS_IOPORT`, and `SCSI`, and selects `SCSI_SPI_ATTRS`.
- `AIC79XX_CMDS_PER_DEVICE` sets the maximum tagged command queue depth per device, defaulting to 32 with an allowed conceptual upper bound of 253 and 0 disabling tagged queueing.
- `AIC79XX_RESET_DELAY_MS` sets the initial bus reset settle delay, defaulting to 5000 ms.
- `AIC79XX_BUILD_FIRMWARE` controls whether firmware include files are regenerated during the kernel build.
- `AIC79XX_DEBUG_ENABLE`, `AIC79XX_DEBUG_MASK`, and `AIC79XX_REG_PRETTY_PRINT` control compiled debug code, debug bit selection, and register decode tables.

## Control Flow
Kconfig does not execute runtime logic, but it determines which objects and generated files the Makefile builds. Enabling `SCSI_AIC79XX` causes `aic79xx.o` to be built. Enabling firmware or register pretty printing changes whether generated register/sequence headers and pretty-print sources are produced or consumed from shipped files.

## Dependencies
- Depends on the kernel Kconfig system and symbols `PCI`, `HAS_IOPORT`, `SCSI`, and `PREVENT_FIRMWARE_BUILD`.
- Selects `SCSI_SPI_ATTRS`, coupling the driver to SPI transport attribute support.
- Help text references `Documentation/scsi/aic79xx.rst` and debug bit definitions in `drivers/scsi/aic7xxx/aic79xx.h`.

## Integration Points
- Consumed by `drivers/scsi/aic7xxx/Makefile` through `CONFIG_SCSI_AIC79XX`, `CONFIG_AIC79XX_BUILD_FIRMWARE`, and `CONFIG_AIC79XX_REG_PRETTY_PRINT`.
- Debug mask text aligns with `AHD_SHOW_*` flags in `aic79xx.h`.
- Queue depth and reset delay symbols are typically consumed by the AIC79xx OSM/core sources outside this listed file subset.

## Risks
- Raising command depth may increase memory pressure in the SCSI mid-layer when many devices are attached.
- Firmware rebuild requires external tools (`lex`, `yacc`, db v1 library) and can make ordinary builds environment-sensitive.
- Debug code defaults to compiled in; runtime debug mask controls verbosity but compiled code still exists.
- Misconfigured dependencies could expose the driver on systems without required PCI/I/O-port support.

## Test/Build Signals
- `SCSI_AIC79XX=m/y` should produce the `aic79xx` module/built-in object through the Makefile.
- `AIC79XX_BUILD_FIRMWARE=y` should invoke the `aicasm` path and regenerate `aic79xx_seq.h`/`aic79xx_reg.h`.
- `AIC79XX_REG_PRETTY_PRINT=y` should include or generate `aic79xx_reg_print.c`.
- Configuration testing should cover disabled, module, built-in, firmware-regeneration, and pretty-print combinations.
