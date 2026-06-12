# Research: sources/linux/scripts/Makefile.autofdo

## Purpose
This fragment defines Clang AutoFDO compiler and linker flags for profile-guided kernel builds.

## Important APIs/data structures
It exports `CFLAGS_AUTOFDO_CLANG` and augments `KBUILD_LDFLAGS` for ThinLTO. Inputs include `CONFIG_AUTOFDO_CLANG`, `CLANG_AUTOFDO_PROFILE`, `CONFIG_DEBUG_INFO`, and `CONFIG_LTO_CLANG_THIN`.

## Control flow
The file starts with discriminator/debug-info flags, conditionally adds sample-profile use and function-section flags, and adds ThinLTO plugin options when LTO is enabled.

## Dependencies
It depends on Clang/LLD support for AutoFDO, sample profile files, and the compiler probing infrastructure included earlier.

## Integration points
`Makefile.lib` adds `CFLAGS_AUTOFDO_CLANG` to opted-in kernel objects through `AUTOFDO_PROFILE` variables.

## Risks
Missing or stale profile files can break or misguide optimized builds. The flags are Clang-specific and must be kept compatible with LTO mode.

## Test/build signals
Successful builds show AutoFDO flags in compile commands and LTO sample-profile flags in link commands when enabled.
