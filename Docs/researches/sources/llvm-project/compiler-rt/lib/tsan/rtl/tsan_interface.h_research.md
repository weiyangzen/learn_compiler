# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface.h

## Purpose
This header defines the main public and compiler-facing TSan C interface. It is intentionally lightweight and declares entry points inserted by instrumentation, used by tests, or called by programs that need report, fiber, external race, memory range, and atomic APIs.

## Important APIs/Data Structures
The C ABI includes initialization, scalar memory access callbacks, unaligned access callbacks, PC-qualified access callbacks, vptr callbacks, memory intrinsic wrappers, function entry/exit, ignore scopes, report inspection APIs, address-location APIs, allocation-stack APIs, fiber APIs, and external race tagging APIs. In namespace `__tsan`, it defines atomic ABI types `a8`, `a16`, `a32`, `a64`, optional `a128`, enum `morder`, and declares all `__tsan_atomic*` functions.

## Control Flow
The header itself has no runtime control flow. Its structure separates non-Go public instrumentation APIs under `#if !SANITIZER_GO`, then exits `extern "C"` before defining TSan-private C++ atomic types and re-entering `extern "C"` for atomic ABI declarations.

## Dependencies
It includes only `sanitizer_common/sanitizer_internal_defs.h`, as the comment requires no other headers. It depends on sanitizer visibility attributes, `ThreadID`, `uptr`, and platform macro definitions such as `SANITIZER_GO`.

## Integration Points
Compiler instrumentation, runtime implementation files, tests, and user code all depend on this ABI. `tsan_interface.cpp`, `tsan_interface.inc`, `tsan_interface_atomic.cpp`, `tsan_interceptors_memintrinsics.cpp`, and Apple interceptors implement or call declarations from this header.

## Risks
The ABI is stable and comments explicitly warn that atomic declarations must match the public atomic header. Changing types, ordering enum values, attributes, or names can break compiler-generated code and language runtimes. Adding includes can introduce dependency cycles or C compatibility issues.

## Test/Build Signals
Signals include C and C++ compilation of instrumented programs, exported symbol checks, Go/non-Go conditional builds, int128 availability builds, and tests that inspect reports through `__tsan_get_report_*` APIs.
