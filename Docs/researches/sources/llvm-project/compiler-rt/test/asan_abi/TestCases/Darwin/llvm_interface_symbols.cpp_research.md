# Research: sources/llvm-project/compiler-rt/test/asan_abi/TestCases/Darwin/llvm_interface_symbols.cpp

## Purpose
Checks the exported ASan ABI interface symbol set on Darwin by referencing the LLVM interface surface expected to link from sanitized code.

## Important APIs/Data Structures
- Local entry points/helpers: `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `main`.

## Dependencies
- ASan ABI tests depend on the ASan ABI lit suite and compiler/runtime substitutions configured for interface-link validation.
- Unsupported or excluded configurations: `ios`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_asan_abi -O0 -c -fsanitize-stable-abi -fsanitize=address %s -o %t.o` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.

## Test/Build Signals
- 26 `RUN` directive(s) describe the build/run matrix.
- Unsupported: `ios`.
- Representative run coverage: `%clang_asan_abi -O0 -c -fsanitize-stable-abi -fsanitize=address %s -o %t.o; %clangxx -c %p/../../../../lib/asan_abi/asan_abi.cpp -o asan_abi.o; %clangxx -dead_strip -o %t %t.o -fsanitize-stable-abi -fsanitize=address asan_abi.o && %run %t 2>&1`...`
