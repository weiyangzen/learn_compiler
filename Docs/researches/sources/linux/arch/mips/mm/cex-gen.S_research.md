# Research: sources/linux/arch/mips/mm/cex-gen.S

## Purpose
This assembly file provides the generic cache-error exception vector used by the R4K-style backend on CPUs that do not need a specialized handler.

## Important APIs/Data Structures
The important symbol is `except_vec2_generic`. Its job is not to diagnose errors itself but to transition the processor into a minimally safer uncached state and jump to the C-side cache-error handler.

## Control Flow
On entry the vector clears the KSEG0 cache-mode bits in CP0 `Config`, forces uncached mode, waits a few cycles for the change to take effect, and then branches to `cache_parity_error`. There is no attempt to save broad machine state because the vector must fit within the fixed exception slot and must avoid touching more state than necessary.

## Dependencies
It depends on low-level MIPS exception-vector conventions, CP0 config semantics, and the presence of a `cache_parity_error` handler elsewhere in the architecture code. Visible compile-time dependencies include `<asm/asm.h>`, `<asm/regdef.h>`, `<asm/mipsregs.h>`, `<asm/stackframe.h>`.

## Integration Points
This vector is installed by `r4k_cache_error_setup()` in `c-r4k.c` as the default cache-error entry path for non-SB1 CPUs that still use the generic R4K backend.

## Risks
The file runs in one of the least reliable execution contexts in the system. Any extra instruction, bad hazard assumption, or accidental cached access can make the machine unrecoverable before the higher-level handler gets control.

## Test/Build Signals
Build signals are successful assembly and correct placement into the exception-vector copy path. Runtime validation is indirect: the vector must transfer control to the cache-error handler when a generic cache exception occurs.
