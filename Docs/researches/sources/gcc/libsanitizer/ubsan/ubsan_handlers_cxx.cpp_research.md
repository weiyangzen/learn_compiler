# Research: sources/gcc/libsanitizer/ubsan/ubsan_handlers_cxx.cpp

## Purpose
Implements the C++-specific UBSan handlers for dynamic type cache misses, bad vptr checks, control-flow-integrity type mismatches, and function type mismatches.

## Important APIs/Data Structures
- Key APIs/symbols: `HandleDynamicTypeCacheMiss`, `checkDynamicType`, `ignoreReport`, `__ubsan_handle_dynamic_type_cache_miss`, `__ubsan_handle_dynamic_type_cache_miss_abort`, `__ubsan_handle_cfi_bad_type`, `Diag`, `internal_strcmp`, `handleFunctionTypeMismatch`, `checkTypeInfoEquality`, `__ubsan_handle_function_type_mismatch_v1`, `__ubsan_handle_function_type_mismatch_v1_abort`.

## Control Flow
The dynamic-type path first consults the type-hash cache, falls back to ABI-specific RTTI inspection, and only reports after suppression checks and cache validation fail. The CFI/function-type paths then symbolize the offending site and explain either the real object type or the actual function definition site.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_handlers.h"`, `"ubsan_handlers_cxx.h"`, `"ubsan_diag.h"`, `"ubsan_type_hash.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_suppressions.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`.

## Integration Points
This file is the main consumer of `ubsan_type_hash.*` and the reason some UBSan objects must be compiled with RTTI enabled. It also depends on the common diagnostics and suppression layers just like the non-C++ handlers.

## Risks
RTTI and ABI handling are fragile across platforms, which is why the file is split from the generic handlers and compiled with different flags. False negatives are acceptable in some cache or ABI-corner cases, but false positives or crashes here would seriously undermine vptr/CFI usability.

## Test/Build Signals
Signals include RTTI-enabled compilation, successful linkage against the C++ ABI, and runtime tests for `-fsanitize=vptr` and CFI-related instrumentation. The presence of both recoverable and abort variants is also part of the build surface.
