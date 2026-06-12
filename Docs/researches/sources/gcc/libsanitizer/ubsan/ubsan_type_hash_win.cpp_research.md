# Research: sources/gcc/libsanitizer/ubsan/ubsan_type_hash_win.cpp

## Purpose
Implements the Microsoft C++ ABI side of UBSan dynamic-type inspection, but today only partially.

## Important APIs/Data Structures
- Key types: `CompleteObjectLocator`, `CompleteObjectLocatorAbs`.
- Key APIs/symbols: `checkDynamicType`, `getDynamicTypeInfoFromVtable`, `checkTypeInfoEquality`.
- Build/feature gates: `SANITIZER_WINDOWS`.

## Control Flow
The file carefully validates the complete-object-locator structure that may sit ahead of a vtable and extracts a type name if RTTI is present. In contrast, `checkDynamicType` and `checkTypeInfoEquality` are still stubbed out, which means this backend currently provides only limited dynamic-type insight.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_platform.h"`, `"ubsan_platform.h"`, `"ubsan_type_hash.h"`, `"sanitizer_common/sanitizer_common.h"`, `<typeinfo>`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_WINDOWS`.

## Integration Points
It is the Windows counterpart to the Itanium backend and is used by the same C++ handler layer, but only on `_MSC_VER` builds.

## Risks
The obvious risk is incompleteness: some Windows C++ type checks will fall back to conservative behavior or lack full validation because the backend is not feature-parity with the Itanium implementation. The careful pointer-access checks are there to avoid crashing on RTTI-less objects.

## Test/Build Signals
Build signals are mostly Windows-specific C++ UBSan builds and any tests that inspect vtable-derived type names. The stubbed functions are a meaningful research observation because they define current capability limits.
