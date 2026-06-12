# Research: sources/gcc/libsanitizer/ubsan/ubsan_type_hash.cpp

## Purpose
Defines the shared global cache storage for UBSan dynamic-type checks and the small ABI-independent helper that extracts dynamic type info from an object’s vptr.

## Important APIs/Data Structures
- Key APIs/symbols: `getDynamicTypeInfoFromObject`.

## Control Flow
The file itself is thin: it allocates the vptr-type cache array and forwards object-based queries to the ABI-specific vtable decoding routines.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_type_hash.h"`, `"sanitizer_common/sanitizer_common.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`.

## Integration Points
It sits above `ubsan_type_hash_itanium.cpp` or `ubsan_type_hash_win.cpp` and below the C++-specific handlers that ask whether an object really matches an expected dynamic type.

## Risks
Even though the implementation is small, the cache is globally visible state for vptr checks. False negatives are acceptable in some cache-collision scenarios, but the shared helper must still avoid crashing on invalid objects by deferring careful validation to the ABI-specific code.

## Test/Build Signals
Signals include successful linkage of the cache symbol and correct cooperation with whichever ABI-specific type-hash backend is active on the target.
