# Research: sources/linux/drivers/parport/Kconfig

## Purpose

This Kconfig file defines the build-time configuration surface for Linux parallel-port support. It exposes the core `PARPORT` subsystem, selects architecture-specific and hardware-specific low-level drivers, and gates optional IEEE 1284 support and non-PC parport classification.

## Important APIs/Data Structures

- `ARCH_MIGHT_HAVE_PC_PARPORT` is a hidden architecture-selected capability for PC-style parallel-port hardware.
- `menuconfig PARPORT` enables the core subsystem and depends on `HAS_IOMEM`.
- Driver options include `PARPORT_PC`, `PARPORT_SERIAL`, `PARPORT_PC_PCMCIA`, `PARPORT_IP32`, `PARPORT_AMIGA`, `PARPORT_MFC3`, `PARPORT_ATARI`, `PARPORT_GSC`, and `PARPORT_SUNBPP`.
- `PARPORT_1284` enables advanced IEEE 1284 transfer modes, daisy-chain/probe support, and device ID reporting.
- `PARPORT_NOT_PC` is a hidden marker selected by non-PC low-level drivers.

## Control Flow

- The top-level `PARPORT` option opens the rest of the menu.
- PC-style support is available when the architecture advertises possible PC parport hardware or PCI is present, and also requires `HAS_IOPORT`.
- Specialized platform drivers are conditionally offered by their architecture or bus dependencies, such as `AMIGA`, `ATARI`, `ZORRO`, `SGI_IP32`, `SBUS`, and `GSC`.
- `PARPORT_GSC` is hidden, defaults to `GSC`, and selects `PARPORT_NOT_PC`.
- `PARPORT_1284` is an optional feature inside the parport menu rather than a separate module option.

## Dependencies

- Architecture symbols: `AMIGA`, `ATARI`, `GSC`, `PARISC`, `SGI_IP32`, `SBUS`, and `ARCH_MIGHT_HAVE_PC_PARPORT`.
- Bus and subsystem symbols: `PCI`, `PCMCIA`, `SERIAL_8250_PCI`, `ZORRO`, `HAS_IOPORT`, and `HAS_IOMEM`.
- Documentation references point to `Documentation/admin-guide/parport.rst` and `drivers/parport/BUGS-parport`.

## Integration Points

- The file drives object selection in `drivers/parport/Makefile`.
- Non-PC platform options select `PARPORT_NOT_PC`, allowing other parts of the tree to distinguish platform parports from PC-style hardware.
- `PARPORT_1284` affects compilation of extra objects and conditional code paths in the parport core.

## Risks

- Misconfigured dependencies can hide a hardware driver even when the source is present.
- `PARPORT_PC` defaults are architecture-sensitive; PA-RISC users are specifically warned to use it only for SuperIO parallel ports.
- `PARPORT_GSC` has no prompt, so its availability depends entirely on `GSC`.
- Disabling `PARPORT_1284` removes advanced transfer support and device ID/probing behavior expected by some devices.

## Test/Build Signals

- Build signal: selected symbols should produce the matching `obj-*` entries in `drivers/parport/Makefile`.
- Configuration signal: `PARPORT_1284=y` should add daisy/probe support to the core parport object.
- Platform signal: architecture configs selecting `ARCH_MIGHT_HAVE_PC_PARPORT` or `GSC` determine whether PC and GSC drivers become available.
