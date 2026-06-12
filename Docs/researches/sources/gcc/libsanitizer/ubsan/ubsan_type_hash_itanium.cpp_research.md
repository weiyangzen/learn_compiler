# Research: sources/gcc/libsanitizer/ubsan/ubsan_type_hash_itanium.cpp

## Purpose
Implements dynamic-type validation and RTTI traversal for the Itanium C++ ABI, which covers most Unix-like C++ toolchains used with UBSan.

## Important APIs/Data Structures
- Key types: `type_info`, `__class_type_info`, `__si_class_type_info`, `__base_class_type_info`, `__offset_flags_masks`, `__vmi_class_type_info`, `VtablePrefix`.
- Key APIs/symbols: `name`, `getTypeCacheHashTableBucket`, `isDerivedFromAtOffset`, `checkTypeInfoEquality`, `findBaseAtOffset`, `getVtablePrefix`, `checkDynamicType`, `getDynamicTypeInfoFromVtable`.
- Build/feature gates: `SANITIZER_NON_UNIQUE_TYPEINFO`, `SANITIZER_WINDOWS`.

## Control Flow
The file validates the vtable prefix, walks Itanium RTTI class hierarchies recursively, checks whether the expected base exists at the right offset, and caches successful `(vptr,type)` matches. It also derives human-readable dynamic-type information for diagnostics by locating the subobject at the requested offset.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_platform.h"`, `"ubsan_platform.h"`, `"ubsan_type_hash.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_ptrauth.h"`, `<stdint.h>`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_NON_UNIQUE_TYPEINFO`, `SANITIZER_WINDOWS`.

## Integration Points
This backend is consumed by `ubsan_handlers_cxx.cpp` and depends on platform accessibility checks, pointer-auth stripping on Apple targets, and RTTI object layouts compatible with the Itanium ABI.

## Risks
The implementation consciously accepts benign races in its caches and even some false negatives rather than paying heavy synchronization cost. Virtual-base handling is still partial, and any ABI drift here would directly damage vptr and CFI diagnostics.

## Test/Build Signals
Signals include RTTI-enabled compilation, passing `-fsanitize=vptr` tests on Itanium-ABI targets, and stable behavior across DSOs and ASLR-influenced vptr values.
