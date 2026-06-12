# Research: sources/linux/fs/dlm/memory.c

## Purpose
This file centralizes allocation and freeing of core DLM objects through slab caches and RCU-delayed release.

## Important APIs/Data Structures
It owns slab caches for writequeue entries, midcomms handles, messages, lock blocks (`dlm_lkb`), resources (`dlm_rsb`), and callbacks (`dlm_callback`). Public helpers allocate/free LVBs, RSBs, LKBs, mhandles, writequeue entries, messages, and callbacks.

## Control Flow
`dlm_memory_init()` creates all caches in dependency order and unwinds earlier caches on allocation failure. `dlm_memory_exit()` waits for pending RCU callbacks with `rcu_barrier()` and destroys caches. `dlm_free_rsb()` and `dlm_free_lkb()` release objects via `call_rcu()` so readers can finish safely; LKB release also frees user arguments and user LVB storage when applicable.

## Dependencies
It depends on cache constructors from `lowcomms.c` and `midcomms.c`, DLM internal object definitions, AST/user argument layout from `ast.h`, and kernel slab/RCU infrastructure.

## Integration Points
All major DLM subsystems use these helpers instead of direct allocation for hot objects. Lowcomms and midcomms provide cache creation functions but rely on this file to own cache lifetime.

## Risks
RCU delayed free requires every exit path to wait before destroying caches. User-owned data attached to LKBs is freed only for `DLM_DFL_USER_BIT`, so flag correctness controls memory ownership. `GFP_ATOMIC` allocations can fail under pressure in paths that may be hard to recover from.

## Test/Build Signals
Build signals include complete type definitions and matching cache-creation declarations. Runtime signals include successful DLM module init, no slab use-after-free reports, no leaks of user LVB/user args after LKB release, and clean module unload after `rcu_barrier()`.
