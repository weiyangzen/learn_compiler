# Research: sources/gcc/libgo/go/runtime/testdata/testprogcxx/traceback.cc

## Purpose
This C++ file provides a short native call chain that intentionally crashes, allowing runtime traceback tests to include C++ frames in the observed stack.

## Important APIs/Data Structures
- Global `char *p;`
- Static call chain:
  - `cxxFunction3()`
  - `cxxFunction2()`
- Exported C ABI entry point:
  - `extern "C" int cxxFunction1()`

No custom structs or classes are used.

## Control Flow
`cxxFunction1` calls `cxxFunction2`, which calls `cxxFunction3`. The deepest function writes through `p`, intentionally faulting, and returns `0` only nominally. The layered calls ensure multiple C++ frames appear before the crash.

## Dependencies
- Standard C++ compilation only; no external headers are needed in this file.
- The test harness must initialize `p` to an invalid address or null to trigger the intended crash.

## Integration Points
- The `extern "C"` wrapper gives Go or C code a stable unmangled symbol to invoke while still producing internal C++ frames.
- It complements the C traceback helpers by covering C++ stack unwinding visibility.

## Risks
- This file is intentionally unsafe and process-fatal when executed as intended.
- Because the crash depends on the value of `p`, accidental initialization could weaken the test.

## Test/Build Signals
- Placement under `testprogcxx` rather than `testprogcgo` signals that the runtime is explicitly validating C++ frame handling.
- The nested call chain and deliberate fault show that stack shape, not computation, is the entire purpose.
