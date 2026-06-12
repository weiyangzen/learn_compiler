# Research: sources/llvm-project/libcxxabi/include/__cxxabi_config.h

## Purpose
Defines libc++abi configuration macros for visibility, exception availability, guard ABI shape, pointer authentication, destructor calling convention, and noexcept spelling.

## Important APIs/Data Structures
Key macros include `_LIBCXXABI_ARM_EHABI`, compiler markers, `_LIBCXXABI_*_VIS`, `_LIBCXXABI_WEAK`, `_LIBCXXABI_NO_CFI`, `_LIBCXXABI_GUARD_ABI_ARM`, `_LIBCXXABI_NO_EXCEPTIONS`, `_LIBCXXABI_DTOR_FUNC`, ptrauth field annotations, `_LIBCXXABI_NOEXCEPT`, and `_LIBCXXABI_DISABLE_POINTER_FIELD_PROTECTION`.

## Control Flow
Preprocessor branches select definitions based on architecture, compiler, Windows/Mingw/building-library state, visibility annotations, language exception support, ptrauth availability, and C++ standard level.

## Dependencies
Uses compiler builtins such as `__has_attribute`, `__has_include`, and `__has_feature`, and may include `<ptrauth.h>`.

## Integration Points
Included by public `cxxabi.h` and implementation headers. Its visibility macros control exported ABI declarations and data symbols.

## Risks
Incorrect platform detection changes ABI-visible function signatures or symbol import/export behavior. Pointer-authentication discriminator changes would affect protected exception layout semantics.

## Test/Build Signals
Misconfiguration appears as compile errors, link export/import failures, or ABI layout/assertion failures in runtime source.
