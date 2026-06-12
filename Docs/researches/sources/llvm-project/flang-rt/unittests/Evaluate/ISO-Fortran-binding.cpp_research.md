# Research: sources/llvm-project/flang-rt/unittests/Evaluate/ISO-Fortran-binding.cpp

## Purpose
Non-GTest executable test for the ISO Fortran C descriptor API. It validates the CFI descriptor storage macro and core CFI operations against runtime `Descriptor` behavior and Fortran 2018 expectations.

## Important APIs/data structures
The file tests `CFI_CDESC_T`, `CFI_establish`, `CFI_address`, `CFI_allocate`, `CFI_deallocate`, `CFI_section`, `CFI_select_part`, `CFI_setpointer`, and `CFI_is_contiguous`. It uses `CFI_cdesc_t`, rank/extent/lower-bound arrays, type and attribute constants, and reinterpret casts between `CFI_cdesc_t` and runtime `Descriptor`.

## Control flow
`main` runs a sequence of helper-driven suites. Each helper builds descriptor test spaces across ranks, attributes, types, base addresses, extents, element lengths, bounds, and strides, then checks success codes and descriptor invariants. Section and select-part tests create concrete C/C++ arrays or structs and compare computed CFI addresses with expected memory locations.

## Dependencies
Depends on `flang-rt/runtime/descriptor.h`, `flang/Common/ISO_Fortran_binding_wrapper.h`, and `flang/Testing/testing.h`. Uses C++ type traits and standard layout/offset behavior for component selection.

## Integration points
This file exercises the C descriptor ABI used by C interoperability and by public ISO_Fortran_binding users. It is built as a non-GTest executable by `unittests/Evaluate/CMakeLists.txt` and discovered by the non-GTest lit config.

## Risks
The test assumes `CFI_cdesc_t` and `Descriptor` layout compatibility. It allows some implementation-specific behavior, such as rank-zero storage over-allocation and memory-allocation failure. Address tests rely on manual stride and lower-bound setup, so off-by-one or row/column-order mistakes are high-value failures.

## Test/build signals
Passing signal is a zero exit from `ISO-Fortran-binding.test` through `testing::Complete()`. Failures identify descriptor ABI regressions, invalid return-code changes, or CFI/runtime layout drift.
