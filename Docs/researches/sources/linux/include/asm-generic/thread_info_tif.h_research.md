# Research: sources/linux/include/asm-generic/thread_info_tif.h

## Purpose
Defines generic thread-info flag bit numbers and masks used by entry, signal, seccomp, and tracing code.

## Important APIs/Data Structures
- Macros and aliases: `_ASM_GENERIC_THREAD_INFO_TIF_H_`, `TIF_NOTIFY_RESUME`, `_TIF_NOTIFY_RESUME`, `TIF_SIGPENDING`, `_TIF_SIGPENDING`, `TIF_NOTIFY_SIGNAL`, `_TIF_NOTIFY_SIGNAL`, `TIF_MEMDIE`, `_TIF_MEMDIE`, `TIF_NEED_RESCHED`, `_TIF_NEED_RESCHED`, `TIF_NEED_RESCHED_LAZY`, `_TIF_NEED_RESCHED_LAZY`, `TIF_POLLING_NRFLAG`, `_TIF_POLLING_NRFLAG`, `TIF_USER_RETURN_NOTIFY`, `_TIF_USER_RETURN_NOTIFY`, `TIF_UPROBE`, and 9 more.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: `<vdso/bits.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
