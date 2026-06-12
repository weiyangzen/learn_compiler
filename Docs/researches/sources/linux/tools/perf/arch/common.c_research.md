# Research: sources/linux/tools/perf/arch/common.c

## Purpose
- Provides common architecture helpers for locating cross-architecture binutils and deciding whether an architecture has a single address space.

## Important APIs/Data Structures
- `perf_env__lookup_objdump()` returns the objdump command path needed for a perf environment.
- `perf_env__single_address_space()` reports whether user and kernel addresses share one address-space classification model.
- Architecture triplet arrays list candidate cross-toolchain prefixes for arc, arm, arm64, powerpc, riscv, s390, sh, sparc, x86, and mips.
- `lookup_path()` and `lookup_triplets()` search `$PATH` for prefixed tools.

## Control Flow
- Native environments use default binutils names without searching cross prefixes.
- If `CROSS_COMPILE` is set, an absolute path must exist or a relative prefix must resolve in `$PATH`.
- Otherwise the code selects an architecture triplet table, searches for `<triplet><tool>`, and returns an allocated path string.
- Unsupported architectures or missing tools emit user-facing errors and return failure.

## Dependencies
- Depends on `perf_env__arch()` from perf environment code and `ui__error()` diagnostics.
- Uses libc environment, path, allocation, and file-existence APIs.

## Integration Points
- Used when perf needs objdump for non-native perf.data analysis.
- The single-address-space helper affects address classification for architectures such as sparc.

## Risks
- Triplet lists can become stale as distributions change toolchain naming.
- The returned path allocation contract requires callers to free non-NULL paths.
- Native mode returns success with a NULL path, so callers must interpret that as default tool name.

## Test/Build Signals
- Build signal is successful compilation of common architecture utilities.
- Runtime signal is perf finding cross objdump automatically or producing the install/override guidance error.
