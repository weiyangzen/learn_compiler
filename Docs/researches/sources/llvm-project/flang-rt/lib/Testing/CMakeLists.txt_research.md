# Research: sources/llvm-project/flang-rt/lib/Testing/CMakeLists.txt

## Purpose

`lib/Testing/CMakeLists.txt` defines the non-GTest testing helper library used by Flang runtime tests.

## Important APIs/Data Structures

It creates a `NonGTestTesting` flang runtime library with `testing.cpp`, `fp-testing.cpp`, recursive public headers, `EXCLUDE_FROM_ALL`, and `LINK_TO_LLVM`.

## Control Flow

CMake gathers headers under `lib/Testing/*.h`, then calls `add_flangrt_library()` to produce a helper target that is available to tests but not built by default.

## Dependencies

It depends on `FLANG_SOURCE_DIR`, the `add_flangrt_library` CMake function, LLVM linkage support, and the two testing source files outside this work item.

## Integration Points

The target supports runtime unit/regression tests that need floating-point and generic test utilities without pulling in GoogleTest.

## Risks

The glob can miss generated headers or include unintended helper headers. `EXCLUDE_FROM_ALL` means tests must depend on the target explicitly.

## Test/Build Signals

Build signals are CMake generation of `NonGTestTesting` and successful compilation when tests request it.
