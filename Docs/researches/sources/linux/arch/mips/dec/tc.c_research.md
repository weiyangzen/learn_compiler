# Research: sources/linux/arch/mips/dec/tc.c

## Purpose
- Supplies TURBOchannel bus helpers for probing bus properties and mapping slot numbers to Linux IRQs on DEC systems.

## Important APIs and Data Structures
- `tc_preadb()` performs a protected byte read with `get_dbe()`.
- `tc_bus_get_info()` fills `struct tc_bus` from PROM-provided bus data and machine-type-specific slot geometry.
- `tc_device_get_irq()` maps a `struct tc_dev` slot number onto `dec_interrupt[]`.

## Control Flow
- `tc_bus_get_info()` rejects systems without `dec_tc_bus`, copies PROM TC information, sets slot base, and fills slot counts/extended slot ranges based on `mips_machtype`.
- `tc_device_get_irq()` uses a switch on slot number, including onboard-device exceptions for DS5000/200.

## Dependencies
- Depends on REX PROM callbacks, machine type, and IRQ routing arrays created in `dec/setup.c`.

## Integration Points
- Serves the generic Linux TURBOchannel subsystem on supported DEC machines.

## Risks
- Slot-to-IRQ mapping is static and board-specific; wrong `mips_machtype` or PROM data yields bad interrupt routing.

## Test/Build Signals
- Signals include successful TC bus discovery and correct IRQ assignment for TC devices across supported machine families.
