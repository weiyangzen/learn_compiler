# Research: sources/linux/arch/mips/mm/cex-oct.S

## Purpose
This assembly file provides the Octeon-specific cache-error exception vector and the small trampoline that reaches the C handlers safely.

## Important APIs/Data Structures
Important symbols are `except_vec2_octeon` and `handle_cache_err`. The vector also writes the D-cache error register into the per-core `cache_err_dcache` array before clearing the hardware register.

## Control Flow
The primary vector must read `CP0_CACHEERR` before any normal memory activity due to documented Octeon errata. It stores that snapshot per core, detects whether the exception is nested by checking `ST0_EXL`, routes nested faults to the non-recoverable path, and otherwise jumps to a second-stage handler that saves full exception state, enters kernel mode, calls `cache_parity_error_octeon_recoverable()`, and returns through the generic exception exit path.

## Dependencies
It depends on Octeon cache-error register semantics, the exported `cache_err_dcache` storage, and the generic MIPS exception-save macros. Visible compile-time dependencies include `<asm/asm.h>`, `<asm/regdef.h>`, `<asm/mipsregs.h>`, `<asm/stackframe.h>`.

## Integration Points
This file is installed by `octeon_cache_error_setup()` in `c-octeon.c` and pairs directly with that file's recoverable/non-recoverable C notifiers.

## Risks
The main risks are exact exception-slot size, erratum-sensitive register ordering, and preserving enough state to survive a recoverable cache error without recursively faulting. The split into a tiny first vector and a second-stage trampoline exists specifically to manage those constraints.

## Test/Build Signals
Build signals are successful assembly and linkage against the Octeon cache backend symbols. Runtime signals are proper recoverable/non-recoverable routing and preserved D-cache error state on Octeon cache exceptions.
