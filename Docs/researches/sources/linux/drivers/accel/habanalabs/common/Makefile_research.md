# Research: sources/linux/drivers/accel/habanalabs/common/Makefile

## Purpose
- Defines the common-object list for the HabanaLabs driver and pulls in subordinate MMU and PCI Makefiles.

## Important APIs/Data Structures
- Included fragments: `common/mmu/Makefile` and `common/pci/Makefile`.
- Main list variable: `HL_COMMON_FILES`.
- Conditional append: `common/hldio.o` when `CONFIG_HL_HLDIO` is set.

## Control Flow
- Kbuild first imports shared MMU and PCI object lists, then defines the common driver sources used by all Habana ASIC families, and conditionally appends direct-I/O support.

## Dependencies
- Depends on the HLDIO config symbol and on the subordinate make fragments.

## Integration Points
- Supplies the reusable driver core pieces that the top-level `habanalabs/Makefile` merges with ASIC-specific objects.

## Risks
- This file is central to the common driver graph; omission or reordering errors can break many builds at once.

## Test/Build Signals
- Build signals: all common driver subsystems, including `asid.o` and `command_buffer.o`, are present in the final module when expected.
- Runtime signals: none directly; this is build metadata.
