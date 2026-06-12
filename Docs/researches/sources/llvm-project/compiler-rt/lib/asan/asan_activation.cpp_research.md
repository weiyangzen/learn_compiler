# Research: sources/llvm-project/compiler-rt/lib/asan/asan_activation.cpp

## Purpose

`asan_activation.cpp` implements ASan's start-disabled activation and deactivation logic by snapshotting runtime options, disabling expensive checking behavior, and later restoring or overriding selected flags.

## Important APIs/Data Structures

The main public-internal functions are `AsanDeactivate()` and `AsanActivate()`. The central data structure is the static `AsanDeactivatedFlags`, which stores `AllocatorOptions`, `malloc_context_size`, `poison_heap`, `coverage`, and `coverage_dir`, and provides `RegisterActivationFlags()`, `OverrideFromActivationFlags()`, and `Print()`.

## Control Flow

Deactivation checks that ASan is not already deactivated, saves allocator/common/poisoning/coverage state, disables memory poisoning, shrinks malloc context collection, turns quarantine off, minimizes redzones, disables allocation/deallocation mismatch checking, allows null returns, and reinitializes the allocator. Activation updates the process name, parses `ASAN_ACTIVATION_OPTIONS` over the saved values, restores poisoning and malloc context size, reinitializes the allocator with restored options, and optionally prints activated flags.

## Dependencies

The file depends on ASan allocator, flags, internal state, mapping, poisoning, and stack headers plus sanitizer_common flag parsing, environment, reporting, and common flags.

## Integration Points

The activation path integrates with `flags()->start_disabled` behavior and allocator reconfiguration. `asan_activation_flags.inc` defines the subset of ASan/common flags accepted at activation time.

## Risks

Activation and deactivation are guarded by a single static boolean and assume correct sequencing. Reinitializing allocator options must preserve redzone invariants and re-poison existing chunks through allocator code. Only the listed activation flags can be overridden; unsupported runtime options will not be applied through this path.

## Test/Build Signals

Runtime signals include `ASAN_OPTIONS=start_disabled=1` suppressing poisoning/quarantine behavior, `AsanActivate()` restoring diagnostics, `ASAN_ACTIVATION_OPTIONS` overriding the supported flags, and verbose output showing the restored allocator and coverage settings.
