# Research: sources/gcc/libphobos/libdruntime/config/mingw/msvc.c

## Purpose
This Windows-specific C shim normalizes differences across Microsoft C runtime variants so druntime/Phobos can link against stable symbol names and initialized standard streams on MinGW builds.

## Important APIs/data structures
- Exported state/functions: `unsigned char msvcUsesUCRT`, `init_msvc`, `_fgetc_nolock`, `_fputc_nolock`, `rewind`, `clearerr`, `feof`, `ferror`, `fileno`, and older-UCRT stubs `_fgetwc_nolock` / `_fputwc_nolock`.
- Weak references `core_stdc_stdin`, `core_stdc_stdout`, `core_stdc_stderr` point at D runtime symbols defined in `core.stdc.stdio`.

## Control flow
- `init_msvc` copies C runtime `stdin/stdout/stderr` into weakly linked druntime globals and flags UCRT usage when `__MSVCRT_VERSION__ >= 0xE00`.
- Several wrappers replace macro-only or unavailable CRT interfaces with callable functions that Phobos expects at link time.
- Legacy wide-character no-lock functions are forwarded to `fgetwc`/`fputwc` for older MSVCRT variants.

## Dependencies
- Depends on `<stdio.h>` and, under MinGW, `<_mingw.h>`.
- Assumes MSVCRT/UCRT internal `FILE` layout fields like `_cnt`, `_ptr`, `_flag`, and `_file` are available.

## Integration points
- Included in druntime sources only for `DRUNTIME_OS_MINGW`.
- Bridges D modules such as `core.stdc.stdio` and `std.stdio` to the concrete Windows C runtime in use.

## Risks
- Direct access to CRT internals is brittle across runtime implementations and header versions.
- Weak references mean initialization silently degrades if matching D symbols disappear or are renamed.
- Function/macro namespace collisions are managed with `#undef`; header changes could break this pattern.

## Test/build signals
- Selected only on MinGW targets via build conditionals.
- Presence of `msvcUsesUCRT` and old-CRT compatibility wrappers signals support for multiple MS runtime generations, not just one toolchain layout.
