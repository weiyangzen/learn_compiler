# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/SingleWorkItemBarrierCheck.h

## Purpose
warns about barriers in kernels that appear to be single-work-item kernels or force NDRange execution.

## Important APIs/Data Structures
- `SingleWorkItemBarrierCheck : ClangTidyCheck`
- `SingleWorkItemBarrierCheck`
- `AOCVersion`

## Control Flow
The file declares the check class, constructor, clang-tidy lifecycle overrides, and any persistent option or helper state. Runtime enters through the owning module factory, then clang-tidy calls matcher registration, optional preprocessor callback registration, `check()`, and option storage according to these declarations.

## Dependencies
Direct includes: `"../ClangTidyCheck.h"`.

## Integration Points
Included by the paired implementation and the `altera` module registration path; declarations define the class contract that check factories instantiate.

## Risks
header/implementation drift can break module registration or option serialization.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid. Option tests should cover default and non-default configuration serialization.
