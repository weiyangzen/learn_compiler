# Research: sources/gcc/libstdc++-v3/crossconfig.m4

## Purpose
`crossconfig.m4` packages libstdc++’s non-native and target-specific configuration policy into reusable autoconf macros. Its main job is to map host triples to a set of predeclared capabilities, selective probes, and feature defines that are safe in cross builds where running test executables is impossible or undesirable.

## Important APIs and data structures
- Primary entry macro: `GLIBCXX_CROSSCONFIG`.
- Target dispatch structure: one large `case "${host}" in ... esac` over platform triplets.
- Probe helpers invoked from each branch: `GLIBCXX_CHECK_COMPILER_FEATURES`, `GLIBCXX_CHECK_LINKER_FEATURES`, `GLIBCXX_CHECK_MATH_SUPPORT`, `GLIBCXX_CHECK_STDLIB_SUPPORT`, `GCC_CHECK_TLS`, `AM_ICONV`, `AC_CHECK_FUNCS`.
- Capability exports via `AC_DEFINE` and `AC_SUBST`, especially `SECTION_FLAGS` and `SECTION_LDFLAGS`.
- Supporting declaration-probe macros: `GLIBCXX_CHECK_MATH_DECL` and `GLIBCXX_CHECK_MATH_DECLS`, which compile small C snippets to detect whether math names are declared in headers.

## Control flow
`GLIBCXX_CROSSCONFIG` begins with a host-triplet `case` and applies one branch per platform family. Some targets are effectively freestanding and perform almost no work, while others declare large sets of `HAVE_*` math or libc capabilities up front. Linux-like targets run the fullest sequence of compiler, linker, math, stdlib, TLS, allocation, locale, and entropy-related probes; restricted targets such as AVR, DJGPP, or VxWorks rely more heavily on hard-coded `AC_DEFINE` declarations.

Several branches export section-splitting flags for link-time garbage collection, and some selectively skip linker probing where GNU `ld` assumptions would be invalid, such as Darwin or VMS. The default case ends in `AC_MSG_ERROR([No support for this host/target combination.])`, making unsupported triples fail early during configure.

After the main dispatch, the file defines `GLIBCXX_CHECK_MATH_DECL` and `GLIBCXX_CHECK_MATH_DECLS`. These switch temporarily to the C language, include `math.h` and `ieeefp.h` when available, and compile a function-pointer reference to each requested symbol. Successful declarations become `HAVE_<FUNC>` preprocessor defines, giving cross configurations a safer declaration-level fallback when runtime/link tests are unavailable.

## Dependencies
- Consumed from `configure.ac`, which delegates non-native target decisions to `GLIBCXX_CROSSCONFIG`.
- Relies on autoconf language-switching and cache APIs such as `AC_CACHE_CHECK`, `AC_LANG_C`, `AC_TRY_COMPILE`, and `AC_DEFINE_UNQUOTED`.
- Assumes the wider libstdc++ macro set from `acinclude.m4` and GCC shared config macros is already loaded.

## Integration points
- Supplies `config.h` capability macros consumed by platform-dependent headers and sources across libstdc++.
- Exports `SECTION_FLAGS` and `SECTION_LDFLAGS` into generated makefiles, affecting compile and link flags for specific targets.
- Bridges cross builds into the same downstream `include/` and `src/` machinery as native builds by replacing executable probes with declarative or compile-only checks.
- The math declaration helper macros are reusable by other configure logic in the same macro namespace.

## Risks
- The large host-triplet switch embeds policy by enumeration, so new platforms or libc variants can fail hard until manually added.
- Hard-coded `HAVE_*` declarations can drift from reality as vendor libraries evolve, creating mismatches between configured headers and actual runtime support.
- Some branches intentionally skip linker probing or use compile-only checks, so success does not guarantee a fully linkable/runtime-correct library on that target.
- Legacy autoconf constructs such as `AC_TRY_COMPILE` make the file sensitive to toolchain modernization.

## Test/build signals
- Its `AC_MSG_ERROR` default shows unsupported targets are meant to surface during configure, not later in compilation.
- The presence of both broad platform branches and fine-grained `AC_CHECK_FUNCS`/declaration probes indicates active use in real cross-build matrices.
- `AC_CACHE_CHECK` use signals that repeated configure runs depend on stable cached answers for performance and reproducibility.
