# Research: sources/linux/drivers/rapidio/switches/Makefile

## Purpose
This Makefile connects RapidIO switch Kconfig symbols to their driver object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_RAPIDIO_CPS_XX) += idtcps.o`
- `obj-$(CONFIG_RAPIDIO_CPS_GEN2) += idt_gen2.o`
- `obj-$(CONFIG_RAPIDIO_RXS_GEN3) += idt_gen3.o`

## Control Flow
- There is no runtime flow; kbuild includes or excludes objects based on configuration.

## Dependencies
- Depends on Kconfig symbols defined in the sibling `Kconfig`.
- The object files depend on the RapidIO core APIs and public RapidIO headers.

## Integration Points
- Controls whether Gen.1, Gen.2, and Gen.3 IDT switch drivers are available to bind to RapidIO devices.
- Modules built here register with the RapidIO bus through `rio_register_driver()`.

## Risks
- If Kconfig symbols are selected without core RapidIO support from the parent build context, compile/link failures would surface.
- Object naming must stay in sync with source filenames and driver Kconfig symbols.

## Test/Build Signals
- `make drivers/rapidio/switches/` or kernel config builds should show the expected object files for selected symbols.
- Modular builds should produce separate modules for selected switch drivers.
