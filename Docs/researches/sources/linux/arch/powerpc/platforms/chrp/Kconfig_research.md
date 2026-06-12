# Research: sources/linux/arch/powerpc/platforms/chrp/Kconfig

## Purpose
Defines the top-level kernel configuration switch for Common Hardware Reference Platform support on 32-bit Book3S PowerPC systems. It encodes the baseline feature set that CHRP boards require from the wider architecture tree.

## Important APIs/Data Structures
The primary artifact is `config PPC_CHRP`. It selects machine-level support blocks such as `MPIC`, `PPC_I8259`, `PPC_RTAS`, `PPC_MPC106`, `PPC_UDBG_16550`, `PPC_HASH_MMU_NATIVE`, and `FORCE_PCI`.

## Control Flow
Kconfig evaluation exposes the boolean choice, applies its dependency on `PPC_BOOK3S_32`, and auto-selects the required subsystems when enabled. Because it defaults to `y`, CHRP remains a baseline platform in builds that target the corresponding architecture family.

## Dependencies
Depends directly on architecture Kconfig symbols and indirectly on the implementations they pull in, especially RTAS, MPIC, legacy PCI, and serial debug support. It does not contain code, but it drives which platform objects and generic subsystems can build together.

## Integration Points
Feeds the CHRP `Makefile` and all `machine_desc` registration code in the CHRP platform directory. The selected symbols also align with the expectations in `setup.c`, `pci.c`, `time.c`, and `nvram.c`.

## Risks
Removing or weakening one of the selected symbols can produce compile-time breakage or boot-time missing hooks, because the CHRP C files assume RTAS, PCI, and interrupt infrastructure exist. The default `y` also means regressions here affect broad 32-bit PowerPC configurations unless explicitly deselected elsewhere.

## Test/Build Signals
Useful signals are that `make oldconfig` surfaces the option correctly, CHRP objects are reachable in the final build, and no missing-symbol errors appear from RTAS, MPIC, or PCI code paths. Boot-time confirmation is successful machine probe and interrupt/PCI discovery on CHRP-compatible firmware trees.
