# Research: sources/gcc/libphobos/m4/druntime/os.m4

## Purpose
This file detects target operating-system traits relevant to druntime: source selection, thread model, feature flags, unwinder style, linker-provided minfo bracketing, TLS metadata support, and link-spec quirks.

## Important APIs/data structures
- Macros: `DRUNTIME_OS_THREAD_MODEL`, `DRUNTIME_CONFIGURE_THREADS`, `DRUNTIME_OS_DETECT`, `DRUNTIME_OS_SOURCES`, `DRUNTIME_OS_FEATURES`, `DRUNTIME_OS_ARM_EABI_UNWINDER`, `DRUNTIME_OS_MINFO_BRACKETING`, `DRUNTIME_OS_DLPI_TLS_MODID`, `DRUNTIME_OS_LINK_SPEC`.
- Key substitutions: `DCFG_THREAD_MODEL`, `OS_DFLAGS`, `DCFG_ARM_EABI_UNWINDER`, `DCFG_MINFO_BRACKETING`, `DCFG_DLPI_TLS_MODID`, `OS_LINK_SPEC`.
- Automake conditionals: `DRUNTIME_OS_*` and `DRUNTIME_OS_POSIX`.

## Control flow
- Parses `target_os` into a normalized OS family and sets source-selection conditionals.
- Queries GDC’s thread model and maps it into druntime thread-interface identifiers.
- Runs targeted platform probes: `getrandom` availability on Linux, ARM EABI unwinder detection, linker support for `__start_minfo`/`__stop_minfo`, presence of `dlpi_tls_modid`, and Solaris TLS linker workaround flags.

## Dependencies
- Uses GDC output, compiler/linker test programs, and target tuple parsing.
- Depends on platform headers like `<unwind.h>`, `<link.h>`, and syscall headers for specific feature probes.

## Integration points
- Drives which D/assembly source files are compiled and which feature booleans generated D code receives.
- Determines whether druntime needs fallback `drtbegin.o`/`drtend.o` support and whether Solaris needs `-z relax=transtls`.

## Risks
- OS parsing is explicit and can miss new tuple variants.
- Several probes are linker-behavior sensitive and can differ between host toolchains even for the same target OS.
- Thread model detection trusts GDC `-v` output format.

## Test/build signals
- The resulting `DRUNTIME_OS_*` conditionals are visible in generated Makefiles.
- Presence of `OS_DFLAGS` or `OS_LINK_SPEC` in generated outputs signals real platform quirks discovered during configure.
