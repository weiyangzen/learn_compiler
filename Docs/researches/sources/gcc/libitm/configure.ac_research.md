# Research: sources/gcc/libitm/configure.ac

## Purpose
Defines libitm's Autoconf configuration flow. It selects install paths, threading requirements, linker and assembler capabilities, symbol versioning, hardware support, and which generated build files are emitted.

## Important APIs/Data Structures
Uses Autoconf/Automake macros such as `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `GCC_CHECK_TLS`, `LIBITM_CHECK_SYNC_BUILTINS`, `LIBITM_ENABLE_SYMVERS`, and `AC_CONFIG_FILES`. Key derived variables are `toolexeclibdir`, `XCFLAGS`, `XLDFLAGS`, `link_itm`, and architecture conditionals like `ARCH_X86`.

## Control Flow
The script parses feature toggles, canonicalizes host/target, computes library install directories, probes toolchain/runtime capabilities, sources `configure.tgt`, then emits `Makefile`, `testsuite/Makefile`, and `libitm.spec`.

## Dependencies
Depends on GCC config macros from `../config`, libtool, pthread availability, assembler feature probes, and target-specific data from `configure.tgt`.

## Integration Points
Feeds substitutions and conditionals consumed by libitm makefiles, testsuite rules, symbol versioning, HTM/AVX/HTM assembler paths, and runtime linker flags.

## Risks
Configuration is highly target-sensitive. Incorrect feature probing can silently choose weaker code paths or reject valid platforms. Pthread detection is a hard build requirement.

## Test/Build Signals
Explicitly configures `testsuite/Makefile`. Build signals include `BUILD_INFO`, `ENABLE_DARWIN_AT_RPATH`, `ARCH_*` conditionals, and `--disable-werror`.
