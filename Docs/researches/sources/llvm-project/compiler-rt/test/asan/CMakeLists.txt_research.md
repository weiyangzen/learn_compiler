# Research: sources/llvm-project/compiler-rt/test/asan/CMakeLists.txt

## Purpose
Configures AddressSanitizer lit test suites, architecture variants, runtime modes, dependencies, and check targets.

## Important APIs/Data Structures
- The source uses compiler-rt lit substitutions such as %clang_asan, %clangxx_asan, %run, %env_asan_opts, and FileCheck where RUN lines are present.
- ASan runtime APIs, allocator interceptors, platform loader hooks, symbolizers, and sanitizer diagnostic text are the key external interfaces for these tests.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.
- The code path intentionally reaches the memory, loader, initialization, symbolization, or platform API condition named by the test file.

## Dependencies
- Depends on compiler-rt lit configuration, ASan runtime libraries, target platform tools, and FileCheck.
- Platform directories depend on host OS services such as dyld, syslog/os_log, malloc zones, dlopen, or AIX/Android lit gating as applicable.
- Depends on surrounding compiler-rt CMake modules, sanitizer supported-architecture variables, and LLVM lit infrastructure.

## Integration Points
- Integrated into the AddressSanitizer lit suite through directory configuration and RUN lines.
- The file contributes platform-specific regression coverage for ASan diagnostics, runtime options, loader behavior, or helper-object linkage.

## Risks
- ASan tests intentionally trigger memory errors or platform loader behavior; a passing run often means the expected diagnostic appears, not that the program exits normally.
- Platform, architecture, symbolizer, and dynamic-runtime availability strongly affect whether the test is applicable.
- FileCheck patterns must stay aligned with stable diagnostic text while avoiding over-specific addresses or platform noise.

## Test/Build Signals
- CMake configure should create the intended lit test suites and check targets without missing dependencies.
