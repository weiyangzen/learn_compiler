# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_win_runtime_thunk.cpp

## Purpose

`ubsan_win_runtime_thunk.cpp` includes the Windows runtime thunk declarations for UBSan.

## Important APIs and Data Structures

It defines `SANITIZER_IMPORT_INTERFACE` and includes `sanitizer_win_defs.h`, which expands the compiler-rt Windows import/thunk interface needed by UBSan runtime builds.

## Control Flow

During compilation on Windows, the include provides imported interface definitions or thunk glue so instrumented objects can link against the sanitizer runtime DLL/import library arrangement.

## Dependencies

It depends on sanitizer Windows definitions and compiler-rt build configuration for Windows dynamic runtimes.

## Integration Points

The file is part of the Windows UBSan runtime packaging path, aligning UBSan symbols with sanitizer-common Windows import behavior.

## Risks

The file is small but ABI/linkage-sensitive; changing the import macro or include can break Windows DLL/import-library resolution.

## Test and Build Signals

Build signals are successful Windows UBSan runtime and thunk library linkage. Runtime signals are instrumented Windows binaries resolving UBSan runtime imports correctly.
