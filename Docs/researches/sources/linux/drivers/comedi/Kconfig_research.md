# Research: sources/linux/drivers/comedi/Kconfig

## Purpose
This Kconfig file defines the build-time feature matrix for the Comedi subsystem: core enablement, debugging, default buffer sizing, bus-specific driver families, shared helper libraries, and optional self-test modules.

## Important APIs/Data Structures
- Top-level `menuconfig COMEDI` gates the entire subsystem.
- Buffer defaults are set by `COMEDI_DEFAULT_BUF_SIZE_KB` and `COMEDI_DEFAULT_BUF_MAXSIZE_KB`; those values flow into runtime module parameters in `comedi_fops.c`.
- Bus families are split into `COMEDI_MISC_DRIVERS`, `COMEDI_ISA_DRIVERS`, `COMEDI_PCI_DRIVERS`, `COMEDI_PCMCIA_DRIVERS`, and `COMEDI_USB_DRIVERS`.
- Internal helper/library symbols include `COMEDI_8254`, `COMEDI_8255`, `COMEDI_KCOMEDILIB`, `COMEDI_AMPLC_DIO200`, `COMEDI_NI_TIO`, and others.

## Control Flow
- Enabling `COMEDI` opens nested menus that expose hundreds of driver symbols.
- Selecting individual hardware drivers often cascades into helper-library symbols through `select`.
- `COMEDI_TESTS` adds optional test modules near the end of the file, separate from hardware-driver menus.

## Dependencies
- Kconfig-level dependencies include `ISA`, `ISA_BUS`, `PC104`, `HAS_IOPORT`, `X86_32`, `COMPILE_TEST`, and bus-specific prerequisites implied by subordinate driver options.
- The file is tightly coupled to `drivers/comedi/Makefile`, which consumes the resulting `CONFIG_COMEDI*` symbols.

## Integration Points
- Core defaults influence runtime behavior in the Comedi core, especially async buffer sizing.
- Helper symbols allow multiple low-level drivers to share implementations without duplicating code.
- The presence of `COMEDI_TEST` and `COMEDI_TESTS*` entries provides a built-in validation path for the subsystem.

## Risks
- Extensive use of `select` can hide dependency implications from users and make configuration graphs harder to reason about.
- Very large menu breadth increases the chance of stale help text or inconsistent dependency expressions across driver families.
- Buffer defaults are global, so misconfiguration affects all async-capable Comedi drivers.

## Test/Build Signals
- `COMEDI_DEBUG` adds debug builds.
- `COMEDI_TEST` and `COMEDI_TESTS` are explicit test/build signals that the subsystem supports in-tree validation scaffolding.
- The menu partitioning by bus type is itself a build signal for which object files should appear from `drivers/comedi/Makefile`.
