# Research: sources/linux/arch/xtensa/include/asm/delay.h

## Purpose
Provides Xtensa busy-wait delay interfaces and calibration hooks.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `__volatile__`, `__bad_udelay`, `__bad_ndelay`, `get_ccount`, `cpu_relax`, `__udelay`, `__delay`, `__ndelay`.
- Important macros/constants include `_XTENSA_DELAY_H`, `__MAX_UDELAY`, `__MAX_NDELAY`, `ndelay`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.

## Dependencies
- Direct header dependencies: `asm/timex.h`, `asm/param.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/timex.h`, `asm/param.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_DELAY_H`, `__MAX_UDELAY`, `__MAX_NDELAY`, `ndelay`.
