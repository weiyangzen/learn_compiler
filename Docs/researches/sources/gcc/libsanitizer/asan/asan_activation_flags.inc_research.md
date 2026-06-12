# Research: sources/gcc/libsanitizer/asan/asan_activation_flags.inc

## Purpose
This include fragment defines the small subset of ASan and common sanitizer flags that may be changed at activation time. It keeps activation-time parsing constrained so `AsanActivate()` only touches options known to be safe and meaningful after startup.

## Important APIs/Data Structures
The file is a macro list rather than normal C++ code. It requires callers to define `ASAN_ACTIVATION_FLAG` and `COMMON_ACTIVATION_FLAG`, then expands entries such as `redzone`, `max_redzone`, `quarantine_size_mb`, `poison_heap`, `allocator_may_return_null`, `malloc_context_size`, `coverage`, and `allocator_release_to_os_interval_ms`.

## Control Flow
There is no direct control flow here. The consumer, currently `AsanDeactivatedFlags::RegisterActivationFlags`, includes this file to register parser bindings, then later reuses the same field list to decide which state can be restored or overridden.

## Dependencies
This file depends on its includer providing the two macros and any parser/storage logic behind them. Conceptually it depends on names defined in `Flags` and `CommonFlags`, but it does not include those declarations itself.

## Integration Points
Its main integration point is `asan_activation.cpp`, where it drives runtime parsing of `ASAN_ACTIVATION_OPTIONS`. It also forms part of the contract between general flag definitions in `asan_flags.inc` and the narrower post-startup reconfiguration mechanism.

## Risks
If a runtime option matters during reactivation but is omitted here, deactivation/activation cycles will not preserve or override it. Because this is macro-driven, misspelled names or mismatched field types are caught only when the includer compiles.

## Test/Build Signals
The file is build-critical only through inclusion in `asan_activation.cpp`. There are no direct tests or symbols, so failures tend to appear as compile errors or as runtime misconfiguration during start-deactivated scenarios.
