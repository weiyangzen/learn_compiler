# Research: sources/llvm-project/libcxx/test/std/utilities/memory/temporary.buffer/depr.verify.cpp

## Purpose
This report covers `sources/llvm-project/libcxx/test/std/utilities/memory/temporary.buffer/depr.verify.cpp`, a libc++ negative compile/diagnostic test in the `<memory>` utilities test tree. The file's purpose is to verify `std::get_temporary_buffer` and `std::return_temporary_buffer` behavior, over-alignment, and deprecation diagnostics as part of the broader `std::get_temporary_buffer` and `std::return_temporary_buffer` coverage. Source comments point at: `Ensure allocator<void> is deprecated`.

## Important APIs/Data Structures
- Primary surface: `std::get_temporary_buffer` and `std::return_temporary_buffer` behavior, over-alignment, and deprecation diagnostics.
- Standard APIs named in the source: `std::get_temporary_buffer`, `std::return_temporary_buffer`.
- Specification/comment cues: `Ensure allocator<void> is deprecated`.

## Control Flow
The file intentionally forms invalid expressions or deprecated/removed API uses and relies on libc++ expected diagnostics. It has 0 compile-time/type checks and no successful runtime path.

## Dependencies
- Direct standard/library includes: `memory`.
- Local libc++ test-support includes: none.
- Harness annotations: `REQUIRES: c++17`.

## Integration Points
- The file lives under libc++ `test/std/utilities/memory` and contributes conformance coverage for `std::get_temporary_buffer` and `std::return_temporary_buffer`.
- It checks public standard-library behavior through the libc++ test harness rather than implementation internals.

## Risks
- Regressions in `std::get_temporary_buffer` and `std::return_temporary_buffer` behavior, over-alignment, and deprecation diagnostics can be silent if only ordinary happy-path allocation or pointer use is tested elsewhere.
- Expected-diagnostic tests are sensitive to wording and overload-resolution changes; losing the diagnostic can expose an unintended API.
- Language-mode and feature annotations are part of the contract; changing them can run the test in modes where the API is absent or deliberately removed.

## Test/Build Signals
- Test mode: negative compile/diagnostic test.
- Header annotations: REQUIRES: c++17.
- Assertion density: 0 compile-time/type checks and 0 runtime assertions.
- Passing signal: the file compiles under the enabled libc++ test configuration; runtime `.pass.cpp` tests must also exit normally.
