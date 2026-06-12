# Research: sources/gcc/libgcobol/posix/shim/stat.cc

## Purpose
`stat.cc` copies fields from the host `struct stat` into a fixed-width `posix_stat_t` buffer whose layout is shared with COBOL code. It is the main ABI translation layer for file metadata.

## Important APIs/data structures
- `extern "C" int posix_stat(const char *pathname, posix_stat_t *statbuf, size_t size)`.
- `struct posix_stat_t` comes from `stat.h` and contains 13 `uint64_t`-backed fields.
- `offset_assert(name, offset)` validates compile-time `offsetof(posix_stat_t, field)` values against hardcoded COBOL offsets and aborts on mismatch.

## Control flow
The function calls `stat(pathname, &sb)` first. It then emits diagnostics if the caller-provided `size` differs from `sizeof(posix_stat_t)` or if `statbuf` is null. Next it runs a block of offset assertions to verify the current C struct layout still matches the last known COBOL offsets. After an `assert(statbuf)`, it copies the selected `struct stat` fields into `statbuf` only when the underlying `stat(2)` call succeeded. Finally it returns the original `stat(2)` error code.

## Dependencies
- Standard headers for `stat(2)` and related types.
- `stat.h` for the surrogate struct and enum definitions.
- Uses `assert`, `fprintf`, and `fflush` for diagnostics.

## Integration points
- Pairs directly with `sources/gcc/libgcobol/posix/shim/stat.h`.
- Expected to match the layout also described in the COBOL copybook referenced by comments in `stat.h`.
- Serves COBOL POSIX wrappers and tests that need filesystem metadata.

## Risks
- ABI/layout drift is the central risk; the hardcoded offsets show the contract is external and brittle.
- Copying only selected `struct stat` fields means the shim intentionally exposes a subset of metadata.
- Debug logging before `assert(statbuf)` suggests the code tries to aid diagnosis, but null `statbuf` remains a hard failure.
- Width truncation is possible on exotic platforms if native types exceed the chosen 64-bit surrogate widths semantically rather than just structurally.

## Test/build signals
- Strong tests verify both field values and exact buffer layout expectations from COBOL.
- The offset assertions are an important runtime build signal in assert-enabled environments.
- Platform-porting work should compare this shim with `sizeofs.c` output and host `struct stat` properties.
