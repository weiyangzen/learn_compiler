# Research: sources/linux/arch/sparc/lib/copy_user.S

## Purpose
Older optimized SPARC user-copy backend with explicit `.fixup` / `__ex_table` handlers for every stage of the transfer.

## Important APIs/Data Structures
- Important entry points: `__copy_user_begin` and `__copy_user`.
- Internal fault handlers such as `bigchunk_fault`, `lastchunk_fault`, `halfchunk_fault`, and `last_shortchunk_fault` are part of the real API contract because exception-table entries jump to them.
- The macro families `MOVE_BIGCHUNK`, `MOVE_LASTCHUNK`, `MOVE_HALFCHUNK`, and `MOVE_SHORTCHUNK` define the major transfer kernels.

## Control Flow
The function compares source/destination alignment, tries to reach a favorable word alignment, uses 128-byte unrolled chunk loops when possible, and then dispatches into jump-table style tail handlers for the remaining 0-112 bytes. Every bulk or tail transfer has an associated fault label that computes 'bytes left' from the saved offset information and returns that count in `%o0`.

## Dependencies
Dependencies are `linux/export.h`, `asm/ptrace.h`, `asm/asmmacro.h`, `asm/page.h`, `asm/thread_info.h`; this file also leans heavily on SPARC section semantics for `.fixup` and `__ex_table`. Build-visible context: `lib-$(CONFIG_SPARC32) += copy_user.o locks.o`

## Integration Points
This is the classic raw user-copy engine for older SPARC code paths. Newer CPU-specific wrappers and patchers in the folder serve the same broad purpose with more specialized copy engines.

## Risks
The file is dense and exception-heavy. The biggest risk is keeping the offset math in the fault paths synchronized with the load/store macros and jump-table layouts.

## Test/Build Signals
The source is 394 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are fault fixups. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
