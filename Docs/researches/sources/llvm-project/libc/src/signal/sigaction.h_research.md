# Research: sources/llvm-project/libc/src/signal/sigaction.h

## Purpose
Declares the LLVM libc implementation header for `sigaction`, allowing platform entrypoint sources and internal users to reference the function in LIBC_NAMESPACE_DECL.

## Important APIs/Data Structures
The visible API declaration is `int sigaction(int signal, const struct sigaction *__restrict libc_new, struct sigaction *__restrict libc_old)`; the header guard and LIBC_NAMESPACE_DECL isolate it from public C headers.

## Control Flow
There is no executable control flow in this header. It provides a prototype and includes the minimal public or hdr type definitions needed by the signature.

## Dependencies
Includes "hdr/types/struct_sigaction.h", "src/__support/macros/config.h".

## Integration Points
The Linux implementation file for `sigaction` includes this header, while CMake wires the implementation into the exported libc entrypoint.

## Risks
Signature drift between this header, the public libc header, and the platform implementation would cause build or ABI mismatches.

## Test/Build Signals
Compilation of the corresponding add_entrypoint_object is the build signal; headers in this subset do not contain standalone tests.
