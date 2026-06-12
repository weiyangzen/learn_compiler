# Research: sources/linux/lib/debugobjects.c

## Purpose
This file implements the generic kernel debug object tracker. It records object lifecycle transitions, detects invalid init/activate/deactivate/destroy/free sequences, offers descriptor-specific fixups, and exposes optional statistics and selftests.

## Important APIs/Data Structures
The main exported APIs are `debug_object_init()`, `debug_object_init_on_stack()`, `debug_object_activate()`, `debug_object_deactivate()`, `debug_object_destroy()`, `debug_object_free()`, `debug_object_assert_init()`, and `debug_object_active_state()`. With `CONFIG_DEBUG_OBJECTS_FREE`, `debug_check_no_obj_freed()` scans an address range for tracked objects. Core structures include `struct debug_obj`, descriptor callbacks in `struct debug_obj_descr`, hash buckets in `struct debug_bucket`, per-CPU/global/free `struct obj_pool` pools, and state values such as `ODEBUG_STATE_INIT`, `ODEBUG_STATE_ACTIVE`, and `ODEBUG_STATE_DESTROYED`.

## Control Flow
Initialization starts with `debug_objects_early_init()`, which initializes hash bucket locks and seeds a static boot pool. `debug_objects_mem_init()` optionally runs selftests, creates a dedicated kmem cache, replaces static objects with dynamic ones, adjusts pool thresholds, and enables the static key. Public lifecycle calls locate a bucket with `get_bucket()`, lookup or allocate a tracker, transition the object state under the bucket lock, and report or invoke fixups outside the lock when misuse is found. Pool refill and freeing move fixed-size batches among per-CPU, global, and deferred-free pools; `free_obj_work()` rate-limits actual kmem-cache frees.

## Dependencies
The file depends on hash lists, raw spinlocks, per-CPU storage, delayed work, debugfs, static keys, kmem caches, CPU hotplug, task stack helpers, and debug object public declarations. Boot parameters `debug_objects` and `no_debug_objects` control the initial enable state.

## Integration Points
Subsystems integrate by defining a `struct debug_obj_descr` with a name, static-object detector, debug hint, and optional fixup callbacks, then calling the exported lifecycle APIs around their object operations. Debugfs exposes `debug_objects/stats` when enabled. CPU hotplug drains per-CPU pools through `object_cpu_offline()`.

## Risks
The tracker runs in low-level and sometimes atomic contexts, so allocation and locking rules are delicate. OOM disables debug objects and clears hash state. Descriptor fixups must avoid recursive misuse and must be callable outside bucket locks. Address hashing by page chunk means range-free scans must handle collisions and repeated fixup retries carefully. Pool accounting is intentionally partly lockless, so statistics are estimates.

## Test/Build Signals
Signals include builds with `CONFIG_DEBUG_OBJECTS`, `CONFIG_DEBUG_OBJECTS_FREE`, `CONFIG_DEBUG_FS`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_PREEMPT_RT`. Runtime signals include the built-in selftest printing success, debugfs stats changing under object activity, and subsystem tests that intentionally trigger lifecycle violations and verify warnings/fixups.
