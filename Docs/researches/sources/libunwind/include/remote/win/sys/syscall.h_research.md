# Research: sources/libunwind/include/remote/win/sys/syscall.h

## Purpose
Reserves the `sys/syscall.h` include name in the Windows compatibility tree so sources that include it continue to compile under MSVC.

## Important APIs/Data Structures
- There are no typedefs, constants, structs, or function declarations.
- The file consists only of `#pragma once` and an `_MSC_VER` guard.

## Control Flow
No runtime or compile-time branching beyond the `_MSC_VER` guard. It is effectively a placeholder include.

## Dependencies
- Intended only for `_MSC_VER` builds.

## Integration Points
- Allows shared source files to include `<sys/syscall.h>` unconditionally without adding per-platform include guards.

## Risks
- Any source that expects real syscall numbers or helper macros from this header will compile only if it never references them; otherwise the omission will surface as compile errors elsewhere.
- Its emptiness can hide portability gaps until a new call site starts depending on missing definitions.

## Test/Build Signals
- Build signal: inclusion succeeds in Windows-targeted builds.
- Negative signal: any future use of syscall constants should fail clearly because this stub intentionally defines none.
