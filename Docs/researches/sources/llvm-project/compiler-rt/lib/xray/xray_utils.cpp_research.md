# Research: sources/llvm-project/compiler-rt/lib/xray/xray_utils.cpp

## Purpose
Implements XRay LogWriter, providing platform-specific output sinks for runtime log/profile data.

## Important APIs/Data Structures
- Includes/imports: "xray_utils.h", "sanitizer_common/sanitizer_allocator_internal.h", "sanitizer_common/sanitizer_common.h", "xray_allocator.h", "xray_defs.h", "xray_flags.h", <cstdio>, <errno.h> (22 total)
- LogWriter exposes Open, Close, WriteAll, Flush, and a platform-specific destructor.
- Utility functions include gcd, lcm, nearest_boundary, next_pow2, min/max, and diff.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.
- Open() creates either a Fuchsia VMO sink or a temporary log file, WriteAll() drains the full byte range, Flush() syncs if needed, and Close() destroys/deallocates the writer.
- Error paths report through sanitizer_common Report and leave logging disabled or partially written rather than throwing exceptions.

## Dependencies
- Direct includes/imports: "xray_utils.h", "sanitizer_common/sanitizer_allocator_internal.h", "sanitizer_common/sanitizer_common.h", "xray_allocator.h", "xray_defs.h", "xray_flags.h", <cstdio>, <errno.h>, <fcntl.h>, <iterator> (22 total)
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
