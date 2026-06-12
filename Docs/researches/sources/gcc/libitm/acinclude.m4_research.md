# Research: sources/gcc/libitm/acinclude.m4

## Purpose
Defines libitm-specific Autoconf macros that probe compiler, assembler, linker, and ABI features before the library is built. This file is the hand-written configuration logic that decides whether optional fast paths such as sync builtins, AVX/RTM, or HTM-related code can be compiled safely.

## Important APIs/Data Structures
The main exported build macros are `LIBITM_CHECK_SYNC_BUILTINS`, `LIBITM_CHECK_64BIT_SYNC_BUILTINS`, `LIBITM_CHECK_ATTRIBUTE_DLLEXPORT`, `LIBITM_CHECK_ATTRIBUTE_ALIAS`, `LIBITM_CHECK_SIZE_T_MANGLING`, `LIBITM_CHECK_AS_AVX`, `LIBITM_CHECK_AS_RTM`, `LIBITM_CHECK_AS_HTM`, `LIBITM_ENABLE`, and `LIBITM_CHECK_LINKER_FEATURES`. The file mostly manipulates cached configure variables such as `libitm_cv_have_sync_builtins`, `libitm_cv_size_t_mangling`, and linker flag outputs like `SECTION_LDFLAGS` and `OPT_LDFLAGS`.

## Control Flow
Each macro performs a compile or link probe with `AC_TRY_COMPILE` or `AC_TRY_LINK`, caches the result, and conditionally emits `AC_DEFINE` values used later by C/C++ and assembly sources. The linker feature macro first normalizes GNU `ld` detection and then derives safe optimization flags only when the linker flavor and version support them.

## Dependencies
Depends on Autoconf/M4 primitives, `libtool.m4`, and `config/cet.m4`, plus compiler support for the tested builtins and inline assembly snippets. Later runtime sources such as `alloc_cpp.cc`, `config/x86/target.h`, `config/x86/x86_avx.cc`, `config/x86/sjlj.S`, `config/powerpc/target.h`, and `config/s390/target.h` consume the generated feature macros.

## Integration Points
`MANGLE_SIZE_T` directly shapes the mangled operator wrappers in `alloc_cpp.cc`. `HAVE_AS_AVX`, `HAVE_AS_RTM`, and `HAVE_AS_HTM` gate architecture-specific transaction and vector paths, while sync-builtin probes influence whether atomic and lock code can use compiler intrinsics.

## Risks
Many probes rely on successful code generation rather than complete runtime validation, so assembler acceptance can still differ from actual hardware availability. The `size_t` mangling probe is especially sensitive because an incorrect result would silently misname exported C++ wrapper symbols.

## Test/Build Signals
Successful `configure` runs should leave cached `libitm_cv_*` results and emit the expected `config.h` defines. Build failures in `alloc_cpp.cc`, `config/x86/*`, `config/powerpc/target.h`, or `config/s390/target.h` usually indicate a mismatch between these probes and the actual toolchain behavior.
