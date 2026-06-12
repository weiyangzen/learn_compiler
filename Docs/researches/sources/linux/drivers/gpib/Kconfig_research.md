# Research: sources/linux/drivers/gpib/Kconfig

## Purpose
- Defines configuration entries for the Linux GPIB driver family.
- Presents the common userspace-facing GPIB core and many hardware-specific PCI, ISA, PCMCIA, USB, GPIO, and OF drivers.

## Important APIs/Data Structures
- `GPIB` is the menuconfig root for IEEE-488/GPIB support.
- `GPIB_COMMON` selects the shared core used by hardware drivers.
- Hardware symbols such as `GPIB_AGILENT_82350B`, `GPIB_AGILENT_82357A`, `GPIB_CB7210`, and `GPIB_CEC_PCI` select bus-specific dependencies and common controller helpers.
- Hidden helper symbols `GPIB_TMS9914` and `GPIB_NEC7210` build common controller-chip support.

## Control Flow
- Configuration enables drivers based on bus dependencies such as `PCI`, `USB`, `ISA_BUS`, `PCMCIA`, `HAS_IOPORT`, and `HAS_IOMEM`.
- Selecting a board driver pulls in `GPIB_COMMON` and, where needed, NEC7210 or TMS9914 controller support.
- No runtime code executes here.

## Dependencies
- Depends on kbuild Makefiles to map each symbol to the matching subdirectory.
- Encodes hardware and architecture constraints needed for I/O port, PCI, PCMCIA, USB, and device-tree access.

## Integration Points
- Connects legacy linux-gpib-compatible hardware drivers to the kernel configuration system.
- Controls which `struct gpib_interface` providers can register at module load.

## Risks
- The file contains a misplaced help line around `GPIB_CB7210`/`GPIB_INES`, so menu text should be reviewed carefully when editing.
- Incorrect dependencies can expose drivers on architectures lacking required I/O primitives.
- Hidden controller-helper selection must match actual source dependencies.

## Test/Build Signals
- `menuconfig` visibility for each hardware class and successful builds across PCI/USB/ISA/PCMCIA configurations are primary signals.
- Link failures against `gpib_common`, `nec7210`, or `tms9914` indicate selection drift.
