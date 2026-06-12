# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/patching-unpatching.c

## Purpose
C-language patch/unpatch test for XRay runtime APIs, including no-function-index builds.

## Important APIs/Data Structures
Uses C23, `enum XRayEntryType`, `__xray_set_handler`, `__xray_patch`, `__xray_unpatch`, `bool called`, and an always-instrumented function.

## Control Flow
The program confirms no handler before patch, handler after patch, and no handler after unpatch.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The C attribute spelling depends on clang C23 support; status and print ordering are the observed contract.

## Test/Build Signals
RUN builds twice with `%clang_xray`, once adding `-fno-xray-function-index`, and checks output with FileCheck.
