# Research: sources/libunwind/configure.ac

## Purpose
`configure.ac` is the authoritative autotools configuration script for `libunwind`. It detects toolchains, host/target architecture, optional libraries, and feature toggles, then emits the conditionals, generated headers, and makefile fragments that drive the Unix build.

## Important APIs/Data Structures
- Core macros: `AC_INIT`, `AM_INIT_AUTOMAKE`, `LT_INIT`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`.
- Architecture helper: `SET_ARCH`.
- Major toggles: `--enable-coredump`, `--enable-ptrace`, `--enable-setjmp`, `--enable-debug`, `--enable-debug-frame`, `--enable-cxx-exceptions`, `--enable-minidebuginfo`, `--enable-zlibdebuginfo`, `--enable-per-thread-cache`, and others.
- Exports many `AM_CONDITIONAL`s for architectures, OS families, DWARF/ELF width, docs/tests, remote-only mode, and optional libraries.

## Control Flow
- Initializes toolchain and libtool support, then probes headers, types, declarations, and functions.
- Normalizes build/host/target CPU names with `SET_ARCH`, decides OS-specific flags, and determines `REMOTE_ONLY` when target and host differ.
- Derives optional component enablement for coredump, ptrace, setjmp, debug frame, C++ exceptions, LZMA/ZLIB support, per-thread cache, and debug mode.
- Finishes by exporting substitutions, generating headers/pkg-config files/makefiles, and conditionally enabling docs and tests.

## Dependencies
- Autoconf, automake, libtool, assembler support, host toolchain, optional `lzma`, `zlib`, `execinfo`, and `latex2man`.
- Feeds every listed Unix build file and many listed headers through generated defines.

## Integration Points
- Source of truth for `Makefile.am` conditionals, installed header selection, debug macros, endianness/ELF feature defines, and remote/local build mode.
- CI-unix exercises this file directly via `autoreconf -i` and `./configure`.

## Risks
- The file mixes many architecture, OS, and feature branches, so regression risk is high when adding new targets.
- Default behaviors are not uniform across architectures; e.g. DWARF, debug-frame, coredump, and exception defaults vary.
- Remote-only cross builds intentionally disable some local features, which can hide target-specific runtime issues until native testing.

## Test/Build Signals
- Primary signals are successful `configure`, generated `include/config.h`, populated substitutions, and correct `AM_CONDITIONAL` outcomes.
- CI-unix covers many of the branches through native and cross-host matrices; CI-win does not use this file.
