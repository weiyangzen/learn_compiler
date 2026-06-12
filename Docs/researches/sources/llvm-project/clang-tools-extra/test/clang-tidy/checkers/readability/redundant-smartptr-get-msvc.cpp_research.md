# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-smartptr-get-msvc.cpp

## Purpose
MSVC compatibility fixture for `readability-redundant-smartptr-get`, using locally modeled smart pointer types rather than relying on standard library implementation details.

## Important APIs/Data Structures
Includes `<cstddef>` and defines minimal smart-pointer-like templates and member functions that resemble MSVC STL shapes. The check targets redundant `.get()` in dereference, member access, comparisons, and boolean contexts.

## Control Flow
Positive expressions expect `.get()` to be removed or replaced with direct smart pointer use. Negative cases preserve calls where raw pointer semantics are required.

## Dependencies
Depends on clang parsing of the local MSVC-like declarations and the redundant-smartptr-get matcher.

## Integration Points
Complements the normal standard-library test by pinning behavior in MSVC-style environments.

## Risks
Different STL implementations expose different type shapes. If the check assumes one implementation, it may miss or misdiagnose MSVC projects.

## Test/Build Signals
Passing requires 28 expected diagnostics and 16 fix checks.
