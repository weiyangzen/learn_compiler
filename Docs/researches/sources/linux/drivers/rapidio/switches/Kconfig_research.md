# Research: sources/linux/drivers/rapidio/switches/Kconfig

## Purpose
This Kconfig file defines build-time options for RapidIO switch support drivers under `drivers/rapidio/switches`.

## Important APIs/Data Structures
- `CONFIG_RAPIDIO_CPS_XX`: tristate support for IDT CPS-16/12/10/8 serial RapidIO switches.
- `CONFIG_RAPIDIO_CPS_GEN2`: tristate support for IDT CPS Gen.2 serial RapidIO switches.
- `CONFIG_RAPIDIO_RXS_GEN3`: tristate support for IDT RXS Gen.3 serial RapidIO switches.

## Control Flow
- Kconfig has no runtime control flow. User configuration selects whether the corresponding switch driver objects are built in, modular, or omitted.

## Dependencies
- The symbols are intended to be consumed by the local Makefile.
- No explicit `depends on` constraints are present in this file, so availability is controlled by the parent RapidIO menu inclusion.

## Integration Points
- `Makefile` maps these symbols to `idtcps.o`, `idt_gen2.o`, and `idt_gen3.o`.
- Selected drivers register `struct rio_driver` instances that populate `struct rio_switch_ops` for matching RapidIO switch devices.

## Risks
- No explicit dependency guard in this fragment means it relies on being sourced only when RapidIO infrastructure is relevant.
- Help text for Gen.2 and Gen.3 says "ITD" instead of "IDT", a documentation typo that does not affect build behavior.

## Test/Build Signals
- Build matrix should verify `n`, `m`, and `y` for each switch symbol.
- Enabling each symbol should produce the matching object through the switch Makefile.
