# Research: sources/linux/tools/perf/ui/libslang.h

## Purpose
Wraps SLang includes and compatibility definitions for perf TUI code.

## Important APIs/Data Structures
Defines `HAVE_LONG_LONG` from glibc features when missing, enables future SLang const/void prototypes, includes `<slang.h>`, and defines `SL_KEY_UNTAB`.

## Control Flow
This is compile-time glue only; including it normalizes SLang feature macros before consuming SLang declarations.

## Dependencies
Depends on glibc `<features.h>` and SLang headers.

## Integration Points
Included by keysyms, TUI setup/util, helpline/progress, and script terminal-reset code.

## Risks
Assumes glibc-style `__GLIBC_HAVE_LONG_LONG`; portability to non-glibc libc may need guarding. Defines a custom `SL_KEY_UNTAB` value that must stay distinct from SLang key codes.

## Test/Build Signals
Build signal is clean compilation against older and newer SLang releases. Runtime signal is shift-tab/untab handling where `SL_KEY_UNTAB` is defined in setup.
