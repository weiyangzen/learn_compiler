# Research: sources/llvm-project/libcxx/src/include/config_elast.h

## Purpose
This header defines `_LIBCPP_ELAST` on platforms where libc++ needs an upper bound for recognized errno values because `strerror` or `strerror_r` cannot safely handle out-of-range inputs.

## Important APIs and Data Structures
The only output is the `_LIBCPP_ELAST` macro when the platform requires one. It may map to `ELAST`, `__ELASTERROR`, Linux/musl constant `4095`, z/OS `1160`, MSVCRT `_sys_nerr - 1`, or AIX `127`. Several platforms intentionally define no value because their libc does not need it.

## Control Flow
The preprocessor checks platform macros in order: existing `ELAST`, LLVM libc, Newlib, NuttX, Fuchsia, WASI, Emscripten, Linux/musl, Apple, MVS, MSVCRT-like, AIX, and finally emits a porting warning if no case matches.

## Dependencies
The header includes libc++ config and either `<stdlib.h>` on MSVCRT-like platforms or `<errno.h>` elsewhere. It depends entirely on compile-time platform macros.

## Integration Points
Error-category and system-error code can use `_LIBCPP_ELAST` to decide when an errno value is outside the platform-supported range. This helps avoid unsafe or meaningless strerror calls.

## Risks
The constants are platform contracts; incorrect values can suppress valid errno messages or allow invalid errno values through. New ports that hit the warning need a deliberate decision about whether `_LIBCPP_ELAST` is necessary.

## Test and Build Signals
Build matrix coverage should confirm expected macro definition or non-definition per target. Error-message tests should include values below, equal to, and above `_LIBCPP_ELAST` on platforms where it is defined.
