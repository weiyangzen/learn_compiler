# Research: sources/linux/arch/powerpc/platforms/44x/ebony.c

## Purpose
Minimal board file for the IBM PPC440GP Ebony evaluation board. It performs generic OF device population, RTC instantiation, and basic machine registration.

## Important APIs/Data Structures
- `ebony_of_bus[]`: OF bus compatibility table.
- `ebony_device_probe()`: calls `of_platform_bus_probe()` and `of_instantiate_rtc()`.
- `define_machine(ebony)`: machine descriptor using UIC IRQs and ppc4xx reset logic.

## Control Flow
- Device init call populates PLB/OPB/EBC devices and creates RTC devices from the tree.
- `ebony_probe()` runs very early with MMU off and simply forces PCI resource reassignment.

## Dependencies
- OF platform core, RTC OF helper, UIC interrupt controller, PCI bridge flags.

## Integration Points
- Fits the generic 44x bring-up pattern where most hardware setup is encoded in device tree and drivers.

## Risks
- Very little board-specific customization means correctness depends heavily on the DT matching the hardware.
- Early probe returns success unconditionally once selected, so mis-selection would route the wrong machine hooks.

## Test/Build Signals
- Build signal is inclusion when `CONFIG_EBONY=y`.
- Runtime signals include successful bus population, RTC registration, and boot with UIC IRQ handling.
