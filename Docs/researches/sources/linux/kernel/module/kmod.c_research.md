# Research: sources/linux/kernel/module/kmod.c

## Purpose
This file implements kernel-side module autoload requests. It formats module names, applies security and concurrency controls, optionally suppresses duplicate requests, and invokes userspace `modprobe`.

## Important APIs/Data Structures
The exported API is `__request_module(bool wait, const char *fmt, ...)`. Internal helpers are `call_modprobe()` and `free_modprobe_argv()`. Global state includes `modprobe_path`, `kmod_concurrent_max`, `MAX_KMOD_CONCURRENT`, and `MAX_KMOD_ALL_BUSY_TIMEOUT`.

## Control Flow
`__request_module()` rejects synchronous requests from async context, handles disabled autoloading via empty `modprobe_path`, formats the module name, asks the security layer, acquires a bounded semaphore with timeout, traces the request, checks duplicate request suppression, and calls `call_modprobe()` if needed. `call_modprobe()` builds argv/envp for `modprobe -q -- <module>`, invokes `call_usermodehelper_exec()`, and announces the result to duplicate waiters.

## Dependencies
The file depends on usermode helper infrastructure, semaphores, security hooks, async context checks, module tracing, string formatting, module parameters/sysctl state from `main.c`, and duplicate suppression hooks from `dups.c` or stubs.

## Integration Points
Kernel subsystems call `request_module()` wrappers that reach `__request_module()`. The sysctl-backed `modprobe_path` is declared in `internal.h` and initialized here from `CONFIG_MODPROBE_PATH`. Duplicate suppression integrates with `CONFIG_MODULE_DEBUG_AUTOLOAD_DUPS`.

## Risks
Recursive or excessive autoloading can consume all kmod slots and time out. Callers must verify that the requested service exists after success because modprobe success does not guarantee the module stayed loaded. Nowait requests cannot always serve as duplicate anchors.

## Test/Build Signals
Successful autoload produces `trace_module_request` events and a modprobe return code. Busy failures log a rate-limited warning. Duplicate configurations should show suppressed duplicate request behavior through `dups.c` warnings.
