# Research: sources/gcc/libgcobol/acinclude.m4

## Purpose

`acinclude.m4` carries `libgcobol`-specific autoconf macros that are meant to be folded into `aclocal.m4` and then consumed by `configure`. Its main substantive contribution is feature detection and linker policy for `_Float128` / `__float128` support and the associated quadmath or IEC 60559 runtime choices.

## Important APIs/Data Structures

- `LIBGCOBOL_CHECK_FLOAT128` is the key macro in this file.
- Output variables exported through `AC_SUBST` are `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, and `USE_IEC_60559`.
- Compile-time feature flags emitted with `AC_DEFINE` include `USE_IEC_60559`, `USE_QUADMATH`, and `HAVE_FLOAT128`.
- The macro relies on cached configure results such as `libgcob_cv_have_float128` and `libgcob_cv_have_as_needed`.

## Control Flow

- The macro initializes all quadmath-related substitutions to empty or disabled defaults.
- If `--disable-libquadmath-support` is active, it only promotes IEC 60559 support when libc support is already known.
- Otherwise it compiles and links a probe program using `_Float128`, `__float128`, `F128` literals, `Q` literals, and `__builtin_huge_valf128()` to decide whether usable float128 support exists.
- If float128 exists, it chooses between IEC 60559 and libquadmath APIs, defines the corresponding preprocessor macros, and probes linker support for `--as-needed` or Solaris `-zignore`.
- It then introspects a `-static-libgcobol -###` link line to synthesize the spec fragment for static quadmath linkage across multiple toolchain styles.
- Finally it decides whether to point at an in-tree `../libquadmath/libquadmath.la` or a system `-lquadmath`, and exports all results for makefile/configure consumers.

## Dependencies

- Includes GCC tree macros from `../config/*.m4` and `../libtool.m4`.
- Uses autoconf primitives such as `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, `AC_LANG_WERROR`, `AC_SUBST`, and `AC_DEFINE`.
- Assumes configure variables like `enable_libquadmath_support`, `have_iec_60559_libc_support`, `CXX`, `LDFLAGS`, and `ac_objext`.
- Depends on the GCC driver’s `-###` output format to reverse-engineer static-link conventions.

## Integration Points

- Feeds `configure` with the substitutions later consumed by `Makefile.in`, `libgcobol.spec`, and the library link line.
- Controls whether runtime code is compiled against IEC 60559 `f128` APIs or the older quadmath `q` APIs.
- Connects `libgcobol` to either in-tree `libquadmath` or the system’s quadmath installation, which affects both build topology and packaging.

## Risks

- The macro depends on nuanced compiler, linker, and driver behaviors; non-GNU or unusual host toolchains may pass configure but produce incorrect `LIBQUADSPEC`.
- Parsing `-###` stderr with `grep` is brittle if GCC driver output changes.
- Feature decisions are cached, so stale `config.cache` data can hide environment changes.
- The logic interleaves IEC 60559 and libquadmath modes; mistakes here can compile the runtime with one API family while linking with another.

## Test/Build Signals

- Build-time success signals are the `AC_CACHE_CHECK` results for float128 support and `--as-needed` handling.
- The exported substitutions become visible later in `Makefile.in` and `libgcobol.spec`; malformed or empty values are a configuration smell.
- There are no direct runtime tests here; the file’s verification surface is configure success plus downstream compile/link health.
