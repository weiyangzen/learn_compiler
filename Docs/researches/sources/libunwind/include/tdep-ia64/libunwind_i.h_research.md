# Research: sources/libunwind/include/tdep-ia64/libunwind_i.h

## Purpose
Implements the core IA-64 target model for libunwind, including preserved-register numbering, script-cache integration, ABI tagging, register-stack bookkeeping, and target hook bindings.

## Important APIs/Data Structures
- `enum ia64_pregnum` enumerates IA-64 preserved and synthetic unwind registers including PSP, BSP, PFS, RNAT, IP, preserved GPRs, NaT bits, predicates, branches, and floating-point registers.
- `ia64_loc_t` abstracts local versus remote location representation.
- `struct unw_addr_space` holds accessor callbacks, ABI metadata, atomic cache generation, dynamic cache state, optional `shared_object_removals`, and a global `ia64_script_cache`.
- ABI constants `ABI_*` and ABI-marker constants classify runtime environments and signal trampolines.
- `struct cursor` stores IP/CFM/PR caches, stack and backing-store pointers, register locations, exception arguments, script hints, NaT bookkeeping, proc-info validity, and a large `rbs_area` array tracking backing-store discontiguities.
- `struct ia64_global_unwind_state` owns initialization state, register save order tables, read-only register values, mempools, and optional debug register names.
- `tdep_*` macros bind generic code to IA-64-specific proc-info lookup, ELF image helpers, register accessors, and unwind-table search.

## Control Flow
- Generic code uses `tdep_find_proc_info` and IA-64 unwind table search to locate procedure metadata.
- Script-cache integration from `script.h` lets IA-64 cache decoded unwind behavior per IP.
- Cursor state tracks both memory stack and register stack; `rbs_area` metadata is used to reason about backing-store transitions across signal stacks or discontinuities.
- Local versus remote access is mediated by `ia64_loc_t` and the registered accessors.

## Dependencies
- Includes `elf64.h`, `mempool.h`, `<stdatomic.h>`, and `script.h`.
- Depends heavily on libunwind core types such as `unw_proc_info_t`, `ucontext_t`, `unw_accessors`, and arch-specific register numbering.

## Integration Points
- Tightly integrated with the IA-64 script cache, register stack engine helpers, proc-info caching, and ELF image discovery.
- Exposes `extern struct ia64_global_unwind_state unw`, making this header central to IA-64 global unwind initialization.
- Supports both local and remote unwinding, with optional remote-only omission of `put_unwind_info`.

## Risks
- The macro `tdep_big_endian(as)` expands using `c->as` rather than its argument, which is context-sensitive and easy to misuse.
- IA-64 complexity is high: register-stack handling, NaT bits, ABI markers, and script caching create many correctness surfaces.
- `rbs_get_base` falls back to a heuristic half-address-space rule in user mode, which can be wrong for unusual backing-store layouts.

## Test/Build Signals
- Build signal: IA-64 objects compile with script-cache and register-stack support enabled.
- Runtime signal: unwinding across normal frames, signal trampolines, and backing-store discontinuities yields stable IP, PR, CFM, BSP, and preserved-register recovery.
