# Research: sources/linux/arch/mips/mm/cex-sb1.S

## Purpose
This assembly file provides the SB1-specific cache-error exception vector, including its limited fast recovery path for some recoverable I-cache errors.

## Important APIs/Data Structures
Important symbols are `except_vec2_sb1` and `handle_vec2_sb1`. The handler uses low memory at `0x170`/`0x178` to preserve `k0` and `k1` without consuming extra registers during the critical early path.

## Control Flow
The vector first saves scratch registers, then either jumps directly to the fatal path or inspects `C0_ERRCTL` to determine whether the fault is a recoverable I-cache error. Recoverable internal I-cache errors invalidate the affected set and return via `eret`; all other cases force uncached mode, establish a valid stack if necessary, and jump into `sb1_cache_error()` for detailed diagnosis.

## Dependencies
It depends on SB1 cache-error register semantics, low-level exception macros, and the C-side SB1 cache-error decoder. Visible compile-time dependencies include `<asm/asm.h>`, `<asm/regdef.h>`, `<asm/mipsregs.h>`, `<asm/stackframe.h>`, `<asm/cacheops.h>`, `<asm/sibyte/board.h>`.

## Integration Points
This file is selected by the SB1 path in `r4k_cache_error_setup()` and feeds the C-side decoder in `cerr-sb1.c` when recovery is not possible.

## Risks
The source comments call out a real race: the low-memory register save area is shared, so reentry from another CPU can corrupt it. The vector is also constrained to fit inside the fixed exception slot, which makes every extra instruction or hazard workaround significant.

## Test/Build Signals
Build signals are successful assembly under SB1 configurations and linkage against `sb1_cache_error()`. Runtime signals are correct early recovery of recoverable I-cache faults and correct escalation to the C handler for everything else.
