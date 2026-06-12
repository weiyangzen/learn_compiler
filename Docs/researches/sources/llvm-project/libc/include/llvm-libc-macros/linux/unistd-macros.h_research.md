# Research: sources/llvm-project/libc/include/llvm-libc-macros/linux/unistd-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/linux/unistd-macros.h` provides platform-specific macro definitions for access, seek, syscall, and POSIX option constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `F_OK`, `X_OK`, `W_OK`, `R_OK`, `_SC_PAGESIZE`, `_SC_PAGE_SIZE`, `_SC_NPROCESSORS_CONF`, `_SC_NPROCESSORS_ONLN`, `_PC_FILESIZEBITS`, `_PC_LINK_MAX`, `_PC_MAX_CANON`, `_PC_MAX_INPUT`, `_PC_NAME_MAX`, `_PC_PATH_MAX`, `_PC_PIPE_BUF`, `_PC_2_SYMLINKS`, `_PC_ALLOC_SIZE_MIN`, `_PC_REC_INCR_XFER_SIZE`, `_PC_REC_MAX_XFER_SIZE`, `_PC_REC_MIN_XFER_SIZE`, `_PC_REC_XFER_ALIGN`, `_PC_SYMLINK_MAX`, `_PC_CHOWN_RESTRICTED`, `_PC_NO_TRUNC`, and 10 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include none declared.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
