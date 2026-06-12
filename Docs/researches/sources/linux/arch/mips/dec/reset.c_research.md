# Research: sources/linux/arch/mips/dec/reset.c

## Purpose
- Implements DEC restart, halt, and power-off behavior by returning control to PROM, and provides a halt-button interrupt handler that triggers the same path.

## Important APIs and Data Structures
- `back_to_prom()` jumps to the PROM entry at `CKSEG1ADDR(0x1fc00000)`.
- `dec_machine_restart()`, `dec_machine_halt()`, and `dec_machine_power_off()` are the exported machine hooks.
- `dec_intr_halt()` is an IRQ handler that invokes `dec_machine_halt()`.

## Control Flow
- All terminal machine-control functions simply jump back to PROM and never return.
- Power-off is treated the same as halt because the hardware lacks a software power switch.

## Dependencies
- Depends on the PROM entry point being valid and on the machine setup code installing these hooks.

## Integration Points
- Used by `dec/setup.c` as `_machine_restart`, `_machine_halt`, `pm_power_off`, and the HALT interrupt action.

## Risks
- If the PROM entry point is wrong or unavailable, all terminal machine-control paths fail catastrophically.

## Test/Build Signals
- Runtime signal is successful return to PROM when reboot, halt, power-off, or halt-button paths are exercised.
