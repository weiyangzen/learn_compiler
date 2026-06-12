# Research: sources/linux/arch/xtensa/include/asm/asm-prototypes.h

## Purpose
Declares Xtensa assembly helper prototypes that C code or generic wrappers call.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `__ashrdi3`, `__ashldi3`, `__bswapdi2`, `__bswapsi2`, `__lshrdi3`, `__divsi3`, `__modsi3`, `__mulsi3`.
- Important macros/constants include `__ASM_PROTOTYPES_H`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.

## Dependencies
- Direct header dependencies: `asm/cacheflush.h`, `asm/checksum.h`, `asm/ftrace.h`, `asm/page.h`, `asm/string.h`, `asm/uaccess.h`, `asm-generic/asm-prototypes.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/cacheflush.h`, `asm/checksum.h`, `asm/ftrace.h`, `asm/page.h`, `asm/string.h`, `asm/uaccess.h`.
- Compile-time behavior is steered by local macros such as `__ASM_PROTOTYPES_H`.
