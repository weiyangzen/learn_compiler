# Research: sources/llvm-project/libcxx/test/std/utilities/memory/default.allocator/allocator_types.deprecated_in_cxx17.verify.cpp

## Purpose
This report covers `sources/llvm-project/libcxx/test/std/utilities/memory/default.allocator/allocator_types.deprecated_in_cxx17.verify.cpp`, a libc++ negative compile/diagnostic test in the `<memory>` utilities test tree. The file's purpose is to verify `allocator_traits<Alloc>::allocator_type` alias preservation as part of the broader `std::allocator` coverage. Source comments point at: `<memory>`; `template <class T>`; `class allocator`.

## Important APIs/Data Structures
- Primary surface: `allocator_traits<Alloc>::allocator_type` alias preservation.
- Standard APIs named in the source: `std::allocator`.
- Specification/comment cues: `<memory>`; `template <class T>`; `class allocator`; `template <class U> struct rebind {typedef allocator<U> other;};`; `reference and const_reference are not provided by std::allocator<void>`.

## Control Flow
The file intentionally forms invalid expressions or deprecated/removed API uses and relies on libc++ expected diagnostics. It has 0 compile-time/type checks and no successful runtime path.

## Dependencies
- Direct standard/library includes: `memory`.
- Local libc++ test-support includes: none.
- Harness annotations: `REQUIRES: c++17`.

## Integration Points
- The file lives under libc++ `test/std/utilities/memory` and contributes conformance coverage for `std::allocator`.
- It checks public standard-library behavior through the libc++ test harness rather than implementation internals.

## Risks
- Regressions in `allocator_traits<Alloc>::allocator_type` alias preservation can be silent if only ordinary happy-path allocation or pointer use is tested elsewhere.
- Expected-diagnostic tests are sensitive to wording and overload-resolution changes; losing the diagnostic can expose an unintended API.
- Language-mode and feature annotations are part of the contract; changing them can run the test in modes where the API is absent or deliberately removed.

## Test/Build Signals
- Test mode: negative compile/diagnostic test.
- Header annotations: REQUIRES: c++17.
- Assertion density: 0 compile-time/type checks and 0 runtime assertions.
- Passing signal: the file compiles under the enabled libc++ test configuration; runtime `.pass.cpp` tests must also exit normally.
