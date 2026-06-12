# Research: sources/libunwind/src/ia64/Gscript.c

## Purpose
- This file implements the IA-64 unwind-script cache and interpreter, a performance layer that compiles parsed unwind state into a compact instruction stream for repeated save-location discovery.
- It exists to avoid reparsing full unwind descriptors on every step when the same IP patterns recur.

## Important APIs/Data Structures
- Key entry points are `ia64_find_save_locs()`, `ia64_validate_cache()`, `ia64_cache_proc_info()`, and `ia64_get_cached_proc_info()`.
- Important data structures are `ia64_script`, `ia64_script_insn`, and `ia64_script_cache`, with either a per-thread cache or an address-space-global cache depending on the configured policy.
- The opcode set `enum ia64_script_insn_opcode` defines the miniature VM used to update cursor save locations and NaT metadata during `run_script()`.

## Control Flow
- The cache layer hashes IP values into small buckets, maintains an LRU chain, invalidates itself when the address-space cache generation changes, and falls back to uncached operation if the cache is disabled or busy.
- `build_script()` creates an `ia64_state_record`, sorts preserved registers into restore order, and emits a sequence of script instructions that reconstruct save locations from PSP, SP, stacked registers, and scratch-register rules.
- `run_script()` interprets the emitted instructions to mutate cursor locations, `ia64_find_save_locs()` coordinates cache lookup/build/run, and the proc-info helpers reuse the same cache as a front-end for lazy `c->pi` population.

## Dependencies
- The file depends on `offsets.h`, `regs.h`, `unwind_i.h`, C11 atomics, the parser in `Gparser.c`, and register access helpers from `Gregs.c` and `Grbs.c`.
- It also depends on cache-validation hooks from `Gtables.c` and dynamic-registration cache maintenance through `unwi_dyn_validate_cache()`.

## Integration Points
- This is the fast path used by `unw_step()` before frame-state updates occur, so stepping performance on repeated code paths depends heavily on it.
- The proc-info cache hooks also reduce repeated unwind-table lookups for the same IP, tying script caching to both stepping and metadata queries.

## Risks
- The script VM is compact but subtle: bugs in emission or interpretation can produce cursor locations that are internally consistent yet wrong, making failures hard to diagnose.
- The cache has concurrency and invalidation concerns because scripts are shared or thread-local depending on policy and must be discarded when underlying code mappings change.

## Test/Build Signals
- Runtime signals include script-cache hits for repeated IPs, correct save-location results matching uncached parsing, and cache flushes when mappings change.
- Build signals are successful atomic-cache compilation and the ability to compile the script opcode and cache structures alongside the parser.
