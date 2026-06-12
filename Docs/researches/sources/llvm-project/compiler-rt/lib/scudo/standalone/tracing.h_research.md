# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tracing.h

## Purpose
Provides Scudo tracing hooks with a compile-time no-op fallback when custom tracing is not enabled.

## Important APIs/Data Structures
The visible API is `SCUDO_SCOPED_TRACE` plus release-to-OS trace name helpers for primary and secondary allocator paths.

## Control Flow
When `SCUDO_ENABLE_TRACING` is defined, this header includes `custom_scudo_tracing.h` and expects concrete definitions there. Otherwise every hook returns `nullptr` or expands away.

## Dependencies
Depends on `common.h` for `scudo::ReleaseToOS`; optional dependency is a platform-provided custom tracing header.

## Integration Points
Allocator code can call tracing helpers unconditionally while builds without tracing pay no runtime cost.

## Risks
The enabled path has a hard contract: the custom header must define all required hooks. The disabled path intentionally erases trace names, so diagnostics relying on them disappear.

## Test/Build Signals
Build variants with and without `SCUDO_ENABLE_TRACING` are the key signals. Runtime signal is external trace emission only in custom tracing builds.
