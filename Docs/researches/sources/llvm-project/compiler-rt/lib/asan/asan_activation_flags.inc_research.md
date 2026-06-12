# Research: sources/llvm-project/compiler-rt/lib/asan/asan_activation_flags.inc

## Purpose

`asan_activation_flags.inc` is an X-macro list of ASan and common runtime flags that can be changed at ASan activation time.

## Important APIs/Data Structures

The file requires includers to define `ASAN_ACTIVATION_FLAG(Type, Name)` and `COMMON_ACTIVATION_FLAG(Type, Name)`. It lists ASan flags such as `redzone`, `max_redzone`, `quarantine_size_mb`, `thread_local_quarantine_size_kb`, `alloc_dealloc_mismatch`, and `poison_heap`, plus common flags such as `allocator_may_return_null`, `malloc_context_size`, `coverage`, `coverage_dir`, `verbosity`, `help`, and `allocator_release_to_os_interval_ms`.

## Control Flow

An includer defines the macros and includes this file to generate registration, parsing, copying, or documentation code for the supported activation flags.

## Dependencies

The file depends on macro definitions supplied by the includer and on the named fields existing in ASan `Flags` or sanitizer_common `CommonFlags`.

## Integration Points

`asan_activation.cpp` includes this file to register activation-specific flags with `FlagParser` and parse `ASAN_ACTIVATION_OPTIONS`.

## Risks

Adding or removing entries changes what can be overridden during activation. The file intentionally errors if required macros are missing, so include order and macro naming are strict.

## Test/Build Signals

Build signals include successful macro expansion in `asan_activation.cpp`. Runtime signals include each listed flag being accepted through `ASAN_ACTIVATION_OPTIONS` and unlisted flags being reported as unrecognized when verbosity enables reporting.
