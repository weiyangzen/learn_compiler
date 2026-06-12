# Research: sources/llvm-project/compiler-rt/test/asan_abi/TestCases/linkstaticlibrary.cpp

## Purpose
Minimal ASan ABI link test proving a sanitized executable can link the static ASan library configuration used by the suite.

## Important APIs/Data Structures
- Local entry points/helpers: `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `main`.

## Dependencies
- ASan ABI tests depend on the ASan ABI lit suite and compiler/runtime substitutions configured for interface-link validation.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_asan_abi  -O2 -c -fsanitize-stable-abi -fsanitize=address -O0 %s -o %t.o` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The primary risk is changing the test stimulus without updating the lit expectations, which could reduce coverage or make the test flaky.

## Test/Build Signals
- 3 `RUN` directive(s) describe the build/run matrix.
- Representative run coverage: `%clang_asan_abi  -O2 -c -fsanitize-stable-abi -fsanitize=address -O0 %s -o %t.o; %clangxx -c %p/../../../lib/asan_abi/asan_abi.cpp -o asan_abi.o; %clangxx -o %t %t.o -fsanitize-stable-abi -fsanitize=address asan_abi.o && %run %t 2>&1`...`
