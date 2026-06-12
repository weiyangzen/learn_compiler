# Research: sources/gcc/libsanitizer/ubsan/ubsan_win_runtime_thunk.cpp

## Purpose
Generates the Windows import/weak-registration thunk layer that lets application modules interact with UBSan when the runtime lives in a DLL or static thunk configuration.

## Important APIs/Data Structures
- Key macros/constants: `SANITIZER_IMPORT_INTERFACE`, `INTERFACE_FUNCTION`, `INTERFACE_WEAK_FUNCTION`.

## Control Flow
The file is driven entirely by preprocessor state: when a runtime thunk mode is enabled it defines the import behavior and then includes `ubsan_interface.inc` to register every weak interface symbol.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_win_defs.h"`, `"sanitizer_common/sanitizer_win_thunk_interception.h"`, `"ubsan_interface.inc"`. Important compile/runtime gates: `SANITIZER_DYNAMIC_RUNTIME_THUNK`, `SANITIZER_STATIC_RUNTIME_THUNK`, `SANITIZER_IMPORT_INTERFACE`.

## Integration Points
This is part of the Windows-specific distribution model for UBSan and depends on the shared symbol list plus sanitizer Windows thunk support headers.

## Risks
The risk is mostly surface completeness: if the interface list changes and the thunk layer is not updated through the shared include, applications can compile but fail to resolve or forward some handlers correctly.

## Test/Build Signals
Windows thunk builds are the direct signal. The use of `ubsan_interface.inc` is the important design choice because it minimizes drift against the core exported interface.
