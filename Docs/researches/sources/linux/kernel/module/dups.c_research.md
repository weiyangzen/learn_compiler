# Research: sources/linux/kernel/module/dups.c

## Purpose
This file suppresses and diagnoses duplicate module autoload requests made through `request_module()`. It reduces duplicated userspace `modprobe` and `finit_module()` work when concurrent requests target the same module name.

## Important APIs/Data Structures
The internal APIs are `kmod_dup_request_exists_wait()` and `kmod_dup_request_announce()`. The main data structure is `struct kmod_dup_req`, containing an RCU list node, module name, completion for the first request, work items for completion and delayed deletion, and the recorded return code. Global state includes `kmod_dup_mutex`, `dup_kmod_reqs`, and the module parameter `module.enable_dups_trace`.

## Control Flow
Callers first invoke `kmod_dup_request_exists_wait()`. It preallocates a request entry, checks for an existing matching request under `kmod_dup_mutex`, installs a new entry for synchronous first requests, or treats the call as a duplicate. Duplicate nowait calls return success immediately; duplicate wait calls wait killably for the first request’s completion and reuse its return value. `kmod_dup_request_announce()` records the first request result and schedules completion work, which wakes waiters and later deletes the RCU entry after 60 seconds.

## Dependencies
The code depends on completions, workqueues, delayed work, mutexes, RCU list traversal, module parameters, and module name length limits. It is compiled only with `CONFIG_MODULE_DEBUG_AUTOLOAD_DUPS`.

## Integration Points
`kmod.c` calls these hooks around `call_modprobe()`. `internal.h` provides no-op stubs when the config is disabled. The feature is documented and configured by `MODULE_DEBUG_AUTOLOAD_DUPS` and trace escalation by `MODULE_DEBUG_AUTOLOAD_DUPS_TRACE`.

## Risks
The first request cannot be anchored if it is nowait, so duplicate suppression is partial. Return-value sharing assumes duplicate callers are satisfied with the first request outcome. RCU deletion and delayed lifetime must protect waiters from use-after-free.

## Test/Build Signals
Runtime signals include duplicate warning messages or `WARN()` stack traces when enabled. Behavior can be observed by concurrent `request_module()` activity for the same name: only one synchronous anchor should run full modprobe work while duplicates wait or return.
