# Research: sources/llvm-project/libc/include/llvm-libc-macros/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/CMakeLists.txt` is the top-level macro-header registry for LLVM libc's generated include tree.

## Important APIs and Data Structures

The important build APIs are the registered header targets `annex_k_macros`, `assert_macros`, `byteswap_macros`, `error_number_macros`, `generic_error_number_macros`, `null_macro`, `fcntl_macros`, `cfloat128_macros`, `cfloat16_macros`, `complex_macros`, `features_macros`, `fenv_macros`, `file_seek_macros`, `stdint_macros`, `float_macros`, `float16_macros`, `limits_macros`, `link_macros`, `malloc_macros`, `math_macros`, `math_function_macros`, `netinet_in_macros`, and 40 more. The source headers named in the registration include `annex-k-macros.h`, `assert-macros.h`, `byteswap-macros.h`, `error-number-macros.h`, `generic-error-number-macros.h`, `null-macro.h`, `fcntl-macros.h`, `cfloat128-macros.h`, `cfloat16-macros.h`, `complex-macros.h`, `features-macros.h`, `fenv-macros.h`, `file-seek-macros.h`, `stdint-macros.h`, `float-macros.h`, `float16-macros.h`, and 47 more.

## Control Flow

CMake defines `add_macro_header`, optionally descends into a target-OS subdirectory, then registers common macro headers while wiring platform-specific replacements when a matching target exists.

## Dependencies

Dependencies are expressed through `DEPENDS` lists such as `.${LIBC_TARGET_OS}.${name}`, `${MACRO_HEADER_DEPENDS}`, `.cfloat128_macros`, `.limits_macros`, `.math_macros`, `.offsetof_macro`, `.null_macro`, `.stdint_macros` and through build variables like `LIBC_TARGET_OS`, `LIBC_TARGET_ARCHITECTURE`, and `LIBC_TYPES_TIME_T_IS_32_BIT` when present.

## Integration Points

These targets are consumed by HdrGen and by other include targets using CMake target names such as `libc.include.llvm-libc-macros.*` or local `.type` dependencies.

## Risks

Incorrect target names or missing dependency edges can make generated headers compile only in lucky include orders. Platform-specific replacements are especially sensitive because the top-level registry changes behavior when an OS-specific target exists.

## Test/Build Signals

Build signals are CMake configuration completing with the expected header targets and downstream generated headers depending on the correct macro/type targets. Test signals include clean incremental rebuilds after changing a registered header and successful multi-target configuration.
