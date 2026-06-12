# Research: sources/llvm-project/libc/src/stdio/baremetal/stderr.cpp

## Purpose
This file defines the baremetal global `stderr` stream pointer for LLVM libc. It maps the public `FILE *` variable to an embedding-provided stdio cookie object.

## Important APIs/Data Structures
- Declares `extern "C" struct __llvm_libc_stdio_cookie __llvm_libc_stderr_cookie`.
- Defines `LLVM_LIBC_VARIABLE(FILE *, stderr)` as a reinterpret cast of that cookie address.
- Includes baremetal OSUtil I/O support and FILE type headers.

## Control Flow
There is no runtime control flow. Static initialization binds the libc `stderr` variable to the external cookie symbol.

## Dependencies
It depends on `src/stdio/stderr.h`, `hdr/types/FILE.h`, `src/__support/OSUtil/baremetal/io.h`, common support, and configuration macros.

## Integration Points
Baremetal stdio functions use this variable for default input or output streams. The actual cookie symbols must be supplied by the baremetal support layer or embedding environment.

## Risks
If the external cookie is absent or has an incompatible layout for the OSUtil hooks, stream I/O will fail at link time or runtime. The cast assumes the cookie representation is intentionally opaque but accepted by the low-level hooks.

## Test/Build Signals
A link test for the baremetal target should resolve `__llvm_libc_stderr_cookie`. Runtime smoke tests should perform I/O through `stderr` and confirm the embedding hook receives the expected stream cookie.
