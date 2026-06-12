# Research: sources/llvm-project/libc/include/llvm-libc-macros/windows/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/windows/CMakeLists.txt` is the windows platform macro-header registry for LLVM libc's generated include tree.

## Important APIs and Data Structures

The important build APIs are the registered header targets `time_macros_ext`. The source headers named in the registration include `time-macros-ext.h`.

## Control Flow

CMake registers the platform-specific macro headers in this directory so the top-level macro registry can depend on them when `LIBC_TARGET_OS` selects this platform.

## Dependencies

Dependencies are expressed through `DEPENDS` lists such as none declared and through build variables like `LIBC_TARGET_OS`, `LIBC_TARGET_ARCHITECTURE`, and `LIBC_TYPES_TIME_T_IS_32_BIT` when present.

## Integration Points

These targets are consumed by HdrGen and by other include targets using CMake target names such as `libc.include.llvm-libc-macros.*` or local `.type` dependencies.

## Risks

Incorrect target names or missing dependency edges can make generated headers compile only in lucky include orders. Platform-specific replacements are especially sensitive because the top-level registry changes behavior when an OS-specific target exists.

## Test/Build Signals

Build signals are CMake configuration completing with the expected header targets and downstream generated headers depending on the correct macro/type targets. Test signals include clean incremental rebuilds after changing a registered header and successful multi-target configuration.
