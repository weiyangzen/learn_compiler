# Research: sources/linux/drivers/scsi/pcmcia/Kconfig

## Purpose
This Kconfig file exposes module choices for 16-bit PCMCIA SCSI adapter support. It gates the low-level PCMCIA SCSI drivers behind SCSI, PCMCIA, module-build, and I/O-port availability constraints.

## Important APIs/Data Structures
- `menuconfig SCSI_LOWLEVEL_PCMCIA` is the top-level switch for PCMCIA SCSI adapter support.
- Driver symbols are `PCMCIA_AHA152X`, `PCMCIA_FDOMAIN`, `PCMCIA_NINJA_SCSI`, `PCMCIA_QLOGIC`, and `PCMCIA_SYM53C500`.
- Dependencies include `SCSI!=n`, `PCMCIA!=n`, `HAS_IOPORT`, and `(!64BIT || COMPILE_TEST)` for NinjaSCSI.
- `select SCSI_SPI_ATTRS` and `select SCSI_FDOMAIN` pull in supporting SCSI functionality for specific drivers.

## Control Flow
Kconfig evaluation first enables the menu when SCSI and PCMCIA are available. The inner driver options are only visible when SCSI, PCMCIA, and module support are active because the comments state these drivers have problems when built in.

## Dependencies
The file depends on the kernel Kconfig language and upstream SCSI/PCMCIA symbols. It assumes low-level PCMCIA SCSI drivers are built as modules.

## Integration Points
The selected symbols drive object inclusion in `sources/linux/drivers/scsi/pcmcia/Makefile`. Help text maps symbols to module names such as `aha152x_cs`, `fdomain_cs`, `nsp_cs`, `qlogic_cs`, and `sym53c500_cs`.

## Risks
- Requiring `m` prevents built-in coverage, so boot-time-only environments cannot use these drivers directly.
- The NinjaSCSI `!64BIT || COMPILE_TEST` guard signals portability concerns on 64-bit systems.
- Help text references documentation outside this work item; correctness here depends on external docs remaining aligned.

## Test/Build Signals
Build validation is Kconfig visibility and module compilation for each selected symbol. A useful configuration signal is that selected modules appear in the generated build as `*_cs.o` modules only when both SCSI and PCMCIA are enabled as supported module-capable subsystems.
