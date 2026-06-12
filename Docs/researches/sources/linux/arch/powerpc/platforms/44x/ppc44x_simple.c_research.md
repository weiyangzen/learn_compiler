# Research: sources/linux/arch/powerpc/platforms/44x/ppc44x_simple.c

## Purpose
Generic machine support for a set of simple 44x boards that need no dedicated board file beyond standard OF population and common interrupt/reset hooks.

## Important APIs/Data Structures
- `ppc44x_of_bus[]`: OF bus match table.
- `board[]`: compatibility list of supported generic boards.
- `ppc44x_probe()`: checks compatibility and enables PCI resource reassignment.
- `define_machine(ppc44x_simple)`: machine descriptor with UIC IRQs.

## Control Flow
- Device init populates common bus devices through `of_platform_bus_probe()`.
- Early machine probe iterates the compatible board list; on the first match it sets `PCI_REASSIGN_ALL_RSRC` and returns success.

## Dependencies
- OF platform core, UIC interrupt support, PCI bridge flags, and common ppc4xx reset support.

## Integration Points
- Used when board-specific quirks are fully encoded in DT and driver logic.
- Selected by many Kconfig board symbols via `PPC44x_SIMPLE`.

## Risks
- Compatibility list is broad; a wrong or overly generic DT compatible string could select this machine when dedicated board code is required.
- No board-specific fixups are possible here.

## Test/Build Signals
- Build signal is inclusion when `CONFIG_PPC44x_SIMPLE=y`.
- Runtime signal is successful boot of listed boards without custom board code.
