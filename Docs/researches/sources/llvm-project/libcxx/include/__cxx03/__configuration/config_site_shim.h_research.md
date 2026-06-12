# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/config_site_shim.h

## Purpose
`config_site_shim.h` adapts generated `__config_site` feature values into the negative/positive macro vocabulary used by libc++ headers.

## Important APIs/Data Structures
It includes `__config_site` and defines or undefines macros such as `_LIBCPP_HAS_NO_THREADS`, `_LIBCPP_HAS_NO_MONOTONIC_CLOCK`, thread API selectors, `_LIBCPP_HAS_NO_VENDOR_AVAILABILITY_ANNOTATIONS`, `_LIBCPP_HAS_NO_FILESYSTEM`, `_LIBCPP_HAS_NO_RANDOM_DEVICE`, `_LIBCPP_HAS_NO_LOCALIZATION`, `_LIBCPP_HAS_NO_UNICODE`, `_LIBCPP_HAS_NO_WIDE_CHARACTERS`, and `_LIBCPP_HAS_NO_TIME_ZONE_DATABASE`.

## Control Flow
For each generated boolean-like macro, preprocessor checks either define the corresponding `HAS_NO` macro or undefine disabled positive selectors. It also normalizes ABI force macros and ASan instrumentation markers.

## Dependencies
It depends on the generated `__config_site` header produced by the libc++ build configuration.

## Integration Points
This shim is included early by compiler/language/platform configuration, making build-system feature choices visible to all libc++ headers.

## Risks
Incorrect normalization can invert feature availability across the entire library. Missing or inconsistent `__config_site` values can enable unsupported headers or hide available functionality.

## Test/Build Signals
Build signals include successful preprocessing for configured feature matrices. Configuration tests should verify each build option produces the expected public/internal macro set.
