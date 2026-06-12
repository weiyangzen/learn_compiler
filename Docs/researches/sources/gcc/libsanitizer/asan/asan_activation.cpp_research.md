# Research: sources/gcc/libsanitizer/asan/asan_activation.cpp

## Purpose
This file implements ASan runtime deactivation and later reactivation, primarily to support low-overhead startup modes such as Android's `start_deactivated`. It snapshots allocator and reporting-related settings, turns poisoning and quarantine down, and can later restore or override them from `ASAN_ACTIVATION_OPTIONS`.

## Important APIs/Data Structures
The central structure is `AsanDeactivatedFlags`, which stores `AllocatorOptions`, `malloc_context_size`, `poison_heap`, `coverage`, and `coverage_dir`. Public entry points are `AsanDeactivate()` and `AsanActivate()`. Internally it uses `RegisterActivationFlags`, `OverrideFromActivationFlags`, and `Print()` to parse the limited activation-time flag subset defined in `asan_activation_flags.inc`.

## Control Flow
`AsanDeactivate()` asserts the runtime is active, snapshots allocator and common flag state, disables poisoning and deep allocation stacks, constructs a minimal allocator configuration with zero quarantine and fixed minimum redzones, then reinitializes the allocator and marks ASan deactivated. `AsanActivate()` is idempotent for already-active runtimes; otherwise it refreshes the process name, reparses activation options from the environment, restores poisoning and stack depth, reinitializes the allocator with restored options, and optionally logs the effective settings.

## Dependencies
The implementation depends on allocator reconfiguration from `asan_allocator.h`, runtime flags from `asan_flags.h`, poisoning and stack-context toggles from internal ASan headers, and common sanitizer flag parsing utilities. It also uses `Verbosity`, `ReportUnrecognizedFlags`, and `InitializeCommonFlags` from sanitizer-common.

## Integration Points
This code is the bridge between startup flag state and the allocator implementation in `asan_allocator.cpp`. It relies on the activation flag subset in `asan_activation_flags.inc`, on common flags storage for coverage settings, and on stack collection settings used by error reporting and debugging paths elsewhere in the runtime.

## Risks
Reactivation only restores the explicitly snapshotted state plus the activation-time override subset, so new runtime knobs must be added here or they will be lost across deactivate/activate cycles. Reinitializing the allocator in a live process is also delicate because it changes quarantine and redzone policy while existing allocations remain in memory.

## Test/Build Signals
This file is compiled into `libasan.la` via `asan_files` in `Makefile.in`. The file contains verbose diagnostics and help-printing paths but no self-tests; practical validation would come from startup-deactivated runtime tests that exercise allocation behavior before and after `AsanActivate()`.
