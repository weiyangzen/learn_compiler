# Research: sources/linux/arch/arm/mach-rockchip/headsmp.S

## Purpose
Defines the Rockchip SRAM-resident secondary-CPU trampoline.

## Important APIs/Data Structures
- `rockchip_secondary_trampoline` is the executable entry.
- `rockchip_boot_fn` is a writable word stored immediately after the trampoline and loaded into `pc`.
- `rockchip_secondary_trampoline_end` marks the copy size used by `platsmp.c`.

## Control Flow
The trampoline is intentionally minimal: it loads the address stored at `rockchip_boot_fn` and branches there. The C-side SMP setup copies this blob into SRAM and fills `rockchip_boot_fn` with `secondary_startup`.

## Dependencies
Depends on ARM linkage macros and on `platsmp.c` populating/copying the symbols into an SRAM region that secondary cores execute after reset.

## Integration Points
This file is the handoff between boot ROM / SRAM secondary start and the generic ARM SMP startup code.

## Risks
Any change in size, symbol order, or relocation assumptions affects the memcpy size and the boot word location used by `platsmp.c`.

## Test/Build Signals
Built only with `CONFIG_SMP`. Runtime proof is successful entry of secondary CPUs into the generic startup path.
