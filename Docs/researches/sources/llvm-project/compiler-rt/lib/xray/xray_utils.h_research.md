# Research: sources/llvm-project/compiler-rt/lib/xray/xray_utils.h

## Purpose
Declares shared XRay utilities, the LogWriter interface, and constexpr math helpers used by XRay allocation and timing code.

## Important APIs/Data Structures
- Includes/imports: <cstddef>, <cstdint>, <sys/types.h>, <utility>, "sanitizer_common/sanitizer_common.h", <zircon/types.h>
- Primary declarations/symbols: LogWriter, T, T, WriteAll, Flush, Close
- LogWriter exposes Open, Close, WriteAll, Flush, and a platform-specific destructor.
- Utility functions include gcd, lcm, nearest_boundary, next_pow2, min/max, and diff.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.

## Dependencies
- Direct includes/imports: <cstddef>, <cstdint>, <sys/types.h>, <utility>, "sanitizer_common/sanitizer_common.h", <zircon/types.h>
- Depends on XRay runtime globals, sanitizer_common support, target ABI conventions, and compiler-emitted sled layouts.
- Assembly files are target-specific and integrate with builtins/sanitizer assembly macro headers where included.

## Integration Points
- Integrated into compiler-rt XRay runtime builds for supported targets.
- Called from compiler-inserted instrumentation sleds or from XRay runtime components that manage logging, timing, or patching.

## Risks
- Runtime utility code runs inside instrumentation paths and should avoid allocation, blocking, or instrumentation recursion where marked.
- Platform-specific branches can diverge in logging behavior and error handling.

## Test/Build Signals
- Build signal is compiler-rt XRay runtime compilation on target configurations that include this architecture or utility.
