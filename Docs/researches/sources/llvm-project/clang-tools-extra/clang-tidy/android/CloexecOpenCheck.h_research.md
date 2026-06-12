# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecOpenCheck.h

## Purpose
adds `O_CLOEXEC` to `open`, `open64`, or `openat` flags.

## Important APIs/Data Structures
- `CloexecOpenCheck : CloexecCheck`
- `CloexecOpenCheck`

## Control Flow
The file declares the check class, constructor, clang-tidy lifecycle overrides, and any persistent option or helper state. Runtime enters through the owning module factory, then clang-tidy calls matcher registration, optional preprocessor callback registration, `check()`, and option storage according to these declarations.

## Dependencies
Direct includes: `"CloexecCheck.h"`. Uses the Android `CloexecCheck` base helpers.

## Integration Points
Included by the paired implementation and the `android` module registration path; declarations define the class contract that check factories instantiate.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; header/implementation drift can break module registration or option serialization.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
