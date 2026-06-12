# Research: sources/linux/scripts/mkcompile_h

## Purpose
`mkcompile_h` generates compile-time identity macros for `include/generated/compile.h`.

## Important APIs/Data Structures
Inputs are `UTS_MACHINE`, compiler version text, and linker executable. Environment variables `KBUILD_BUILD_USER` and `KBUILD_BUILD_HOST` override local user and host names.

## Control Flow
The script resolves compile user and host, queries `$LD -v`, strips compatibility suffixes and trailing spaces, then prints C preprocessor `#define`s for machine, user, host, and compiler/linker text.

## Dependencies
It depends on POSIX shell, `whoami`, `uname`, `sed`, `head`, and a working linker command.

## Integration Points
Kbuild calls it during generated header creation so version banners and module metadata can embed build identity.

## Risks
Unescaped host names or compiler strings could produce awkward C string values; only backslashes in user names are escaped. Linker command failure breaks generation.

## Test/Build Signals
Correct output is four valid C macro definitions on stdout.
