# Research: sources/linux/drivers/gpu/drm/i915/i915_module.c

## Purpose
This file is the i915 kernel module entry and exit implementation. It sequences module-wide subsystem initialization and cleanup around PCI driver registration.

## Important APIs and Data Structures
`init_funcs[]` is an ordered table of `.init` and optional `.exit` callbacks for modeset gating, active objects, contexts, GEM objects, requests, scheduler, VMA resources, mock selftests, PCI registration, and perf sysctl registration. `init_progress` records how far initialization reached.

## Control Flow
`i915_init()` iterates through `init_funcs`. On negative error it unwinds completed entries in reverse order. A positive return is treated as early successful exit and must not have an exit callback. On success, `init_progress` captures the number of initialized entries. `i915_exit()` walks completed entries backward and calls exits. `i915_check_nomodeset()` rejects module load when KMS is disabled by deprecated `i915.modeset=0` or firmware-driver-only conditions.

## Dependencies
The file depends on DRM driver helpers, module macros, global i915 module parameters, and many i915 subsystem module init/exit functions.

## Integration Points
`module_init(i915_init)` and `module_exit(i915_exit)` bind this flow to kernel module loading. PCI device probing begins only after `i915_pci_register_driver()` succeeds.

## Risks
Ordering is important: later subsystems may depend on earlier module-level initialization. Partial unwind only calls exits for entries completed before a failure. The positive-return early-exit convention is narrow and warns if paired with an exit callback.

## Test/Build Signals
Signals include successful module load/unload, correct failure unwinds under fault injection, expected rejection when `nomodeset` behavior disables KMS, and no leaks or duplicate cleanup during unload.
