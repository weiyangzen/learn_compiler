# Research: sources/linux/arch/powerpc/platforms/44x/canyonlands.c

## Purpose
Board support for the AMCC/APM PPC460EX Canyonlands platform. It sets up simple OF platform devices, forces PCI resource reassignment, and applies a board-specific USB PHY/gpio reset sequence.

## Important APIs/Data Structures
- `ppc460ex_of_bus[]`: device-tree bus compatibility list for `of_platform_bus_probe()`.
- `ppc460ex_canyonlands_fixup()`: maps BCSR and GPIO registers, toggles USB reset, and programs alternate GPIO functions.
- `define_machine(canyonlands)`: machine descriptor using UIC interrupts and common reset logic.

## Control Flow
- `machine_device_initcall()` probes OF child buses early in device bring-up.
- `ppc460ex_probe()` forces `PCI_REASSIGN_ALL_RSRC`.
- `ppc460ex_canyonlands_fixup()` finds the board-control and GPIO nodes, resets USB through BCSR7, delays 100 ms, then configures GPIO16/GPIO19 muxing for USB stop signals.

## Dependencies
- Device-tree nodes `amcc,ppc460ex-bcsr` and `ibm,ppc4xx-gpio`.
- Shared 44x GPIO register offsets from `44x.h`.
- UIC interrupt infrastructure and `ppc4xx_reset_system()`.

## Integration Points
- Integrates with OF platform population and the generic 44x machine model.
- The USB fixup directly prepares hardware for later USB controller drivers.

## Risks
- The code performs raw register twiddling with board-specific constants; incorrect DT layout or register mapping causes early boot failures.
- Error handling returns early on missing nodes but still depends on careful `iounmap()` sequencing.

## Test/Build Signals
- Build signal is successful linkage against OF, UIC, and ppc4xx helpers.
- Runtime signal is Canyonlands boot with working PCI resource assignment and functioning USB reset behavior.
