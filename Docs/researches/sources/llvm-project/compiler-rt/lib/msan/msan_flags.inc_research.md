# Research: sources/llvm-project/compiler-rt/lib/msan/msan_flags.inc

## Purpose
Lists MSan-specific runtime flags as macro entries consumed by the flag struct, default initialization, and parser registration.

## Important APIs/Data Structures
Each `MSAN_FLAG(Type, Name, DefaultValue, Description)` entry defines a field. Flags include deprecated `exit_code`, origin history controls, heap/stack poisoning style, malloc/free/dtor poisoning toggles, UMR reporting, signal wrapping, stats/atexit behavior, `halt_on_error`, and `store_context_size`.

## Control Flow
This file requires callers to define `MSAN_FLAG` before inclusion. Different include sites expand the same list into declarations, default assignments, and parser registrations.

## Dependencies
Defaults reference `Origin::kMaxDepth` and weak `__msan_keep_going`, so include context matters. Common flag behavior is handled separately by sanitizer_common.

## Integration Points
Used by `msan_flags.h` and `msan.cpp`. Runtime behavior affects allocator poisoning, destructor poisoning, report generation, signal wrapping, origin-chain depth, and store stack trace depth.

## Risks
Empty descriptions reduce help quality. Inconsistent defaults can alter sanitizer ABI or test expectations. Bounds for origin history and store context are enforced later in `InitializeFlags`.

## Test/Build Signals
Compiler errors catch macro misuse. Runtime tests can set `MSAN_OPTIONS` to exercise each flag; invalid origin bounds produce fatal diagnostics in initialization.
