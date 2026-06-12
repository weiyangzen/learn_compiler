# Research: sources/llvm-project/libcxx/test/std/utilities/memory/storage.iterator/deprecated.verify.cpp

## Purpose
This report covers `sources/llvm-project/libcxx/test/std/utilities/memory/storage.iterator/deprecated.verify.cpp`, a libc++ negative compile/diagnostic test in the `<memory>` utilities test tree. The file's purpose is to verify `std::raw_storage_iterator` construction, assignment, associated types, and deprecation diagnostics as part of the broader `std::raw_storage_iterator` coverage.

## Important APIs/Data Structures
- Primary surface: `std::raw_storage_iterator` construction, assignment, associated types, and deprecation diagnostics.
- Standard APIs named in the source: `std::raw_storage_iterator`.

## Control Flow
The file intentionally forms invalid expressions or deprecated/removed API uses and relies on libc++ expected diagnostics. It has 0 compile-time/type checks and no successful runtime path.

## Dependencies
- Direct standard/library includes: `memory`.
- Local libc++ test-support includes: none.
- Harness annotations: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_RAW_STORAGE_ITERATOR`.

## Integration Points
- The file lives under libc++ `test/std/utilities/memory` and contributes conformance coverage for `std::raw_storage_iterator`.
- It checks public standard-library behavior through the libc++ test harness rather than implementation internals.

## Risks
- Regressions in `std::raw_storage_iterator` construction, assignment, associated types, and deprecation diagnostics can be silent if only ordinary happy-path allocation or pointer use is tested elsewhere.
- Expected-diagnostic tests are sensitive to wording and overload-resolution changes; losing the diagnostic can expose an unintended API.
- Language-mode and feature annotations are part of the contract; changing them can run the test in modes where the API is absent or deliberately removed.

## Test/Build Signals
- Test mode: negative compile/diagnostic test.
- Header annotations: UNSUPPORTED: c++03, c++11, c++14; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_RAW_STORAGE_ITERATOR.
- Assertion density: 0 compile-time/type checks and 0 runtime assertions.
- Passing signal: the file compiles under the enabled libc++ test configuration; runtime `.pass.cpp` tests must also exit normally.
