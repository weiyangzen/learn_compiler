# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/internal_defs.h

## Purpose
`internal_defs.h` defines Scudo’s internal portability macros, attributes, integer aliases, fatal-check machinery, and debug-check behavior.

## Important APIs/data structures
Macros cover visibility, weak symbols, inlining, aliases, printf format checking, branch prediction, prefetch, unused/used, no-return, and `SCUDO_REQUIRE_CONSTANT_INITIALIZATION`. Type aliases include `uptr`, `u8`, `u16`, `u32`, `u64`, `sptr`, and signed fixed-width types. Check macros include `RAW_CHECK`, `CHECK_*`, `DCHECK_*`, and `UNREACHABLE`.

## Control flow
Checks call `reportCheckFailed` and platform `die()` on failure. In non-debug builds, `DCHECK` macros compile to non-evaluating dead expressions that preserve type checking without runtime cost.

## Dependencies
It includes `platform.h` and `<stdint.h>`. It declares platform-provided `outputRaw` and `die`.

## Integration points
Every listed Scudo file uses these definitions for types, assertions, annotations, and symbol properties. Constant-initialization requirements protect global allocator state from dynamic-initializer clobbering.

## Risks
Misusing `CHECK_IMPL` with side-effecting expressions can change behavior due to value capture. Adding allocator members without constant initialization can trigger the documented startup failure mode. Debug checks disappearing in release means invariants must not rely on `DCHECK`.

## Test/build signals
All builds exercise this header. Debug builds validate `DCHECK` paths; compiler support for `require_constant_initialization` validates initialization constraints.
