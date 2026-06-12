# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_common.h

## Purpose
Defines the private common contract used by standalone LSan and by parent sanitizers that link LSan functionality. It centralizes capability gating, chunk state, allocator/thread/platform hooks, report structures, runtime flags, and public interface declarations.

## Important APIs/Data Structures
Important APIs and structures include `CAN_SANITIZE_LEAKS`, `ChunkTag`, `IgnoreObjectResult`, `ScopedStopTheWorldLock`, `Flags`, `LeakedChunk`, `Leak`, `LeakedObject`, `LeakReport`, `CheckForLeaksParam`, `Frontier`, `Region`, `LsanMetadata`, and prototypes for allocator, thread, root scanning, platform, and public entry point functions.

## Control Flow
This header does not execute logic directly, but it defines the control-flow seams: leak checking obtains roots from platform and thread providers, scans ranges into a frontier, tags allocator chunks through `LsanMetadata`, aggregates in `LeakReport`, and invokes platform exit handling when leaks are found.

## Dependencies
Depends on sanitizer_common allocator, range, stack depot, stop-the-world, symbolizer, platform, and thread registry headers. The header deliberately exposes abstract wrappers so the common implementation can be reused by standalone LSan or other sanitizer runtimes.

## Integration Points
Integration points are broad: allocator implementations provide metadata and chunk iteration, thread implementations provide stack/TLS/cache ranges, platform files implement global scanning and stop-the-world, and user-visible weak hooks such as `__lsan_default_options`, `__lsan_is_turned_off`, and `__lsan_default_suppressions` connect application policy.

## Risks
Risks include ABI drift between declarations and platform implementations, architecture gating that accidentally enables unsupported TLS/clone behavior, and incorrect `ChunkTag` semantics causing ignored or reachable chunks to be reported. The inline ABI cookie helpers are sensitive to C++ allocation layout assumptions.

## Test/Build Signals
Build signals are the preprocessor platform matrix and `CAN_SANITIZE_LEAKS` value. Tests should cover supported and unsupported architectures, weak hook linkage, flag registration from `lsan_flags.inc`, and that all platform-specific implementations satisfy the declared hooks.

