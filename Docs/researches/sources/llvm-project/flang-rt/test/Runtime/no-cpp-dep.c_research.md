# Research: sources/llvm-project/flang-rt/test/Runtime/no-cpp-dep.c

## Purpose
Regression test that verifies `libflang_rt.runtime` can be linked from a C program without requiring the C++ runtime library.

## Important APIs/data structures
The file manually declares selected runtime entry points through `RTNAME`: `CpuTime`, `ProgramStart`, `ArgumentCount`, `GetCommandArgument`, `GetEnvVariable`, and `SystemClockCount`. It forward-declares `EnvironmentDefaultList` and `Descriptor` to avoid including C++ headers.

## Control flow
Lit runs the C compiler in C99 mode, adds the flang public include path and runtime library directory, links against `-lflang_rt.runtime` and `-lm`, conditionally adds AIX options, then removes `a.out`. `main` calls representative runtime functions so the linker must resolve the symbols.

## Dependencies
Depends on `flang/Runtime/entry-names.h`, C integer types, `%cc`, `%include`, `%libdir`, and the built flang runtime library.

## Integration points
This is part of the main lit regression suite and checks ABI-level usability by non-C++ clients, especially the flang driver or external C linkers.

## Risks
The hand-written prototypes can drift from actual runtime signatures. The test is unsupported on Windows and CUDA offload, so dependency regressions in those configurations need separate coverage.

## Test/build signals
The signal is successful C-only compilation and link. It does not assert runtime output; failure usually appears as unresolved C++ symbols or missing runtime symbols.
