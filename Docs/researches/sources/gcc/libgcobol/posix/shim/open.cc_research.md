# Research: sources/gcc/libgcobol/posix/shim/open.cc

## Purpose
`open.cc` bridges COBOL-defined open flag and mode bitfields to the host libc `open(2)` API. It lets COBOL code specify a stable, repository-controlled set of bit values while the shim reconstructs native flags.

## Important APIs/data structures
- `extern "C" int posix_open(const char *pathname, int cbl_flags, int cbl_mode)`.
- `flag_bits` maps `cbl::PSX_O_*` enum values from `stat.h` to libc `O_*` constants.
- `mode_bits` maps `cbl::PSX_S_*` mode bits from `stat.h` to libc `S_*` constants.
- Local accumulators: `int flags`, `mode_t mode`.

## Control flow
The function iterates over every known COBOL flag bit and mode bit. For each entry, it checks whether that bit is present in the caller-supplied integer and ORs the corresponding libc bit into the native accumulator. After rebuilding both native values, it calls `open(pathname, flags, mode)` and returns the raw file descriptor or `-1`.

## Dependencies
- Standard headers: `<fcntl.h>`, `<unistd.h>`, `<sys/types.h>`, `<sys/stat.h>`.
- C++ `std::map`.
- Repository-local `stat.h` for the COBOL-side constant definitions.

## Integration points
- Tightly coupled to `sources/gcc/libgcobol/posix/shim/stat.h` enums.
- Intended to be called from generated or handwritten COBOL POSIX UDFs.
- Failure reporting flows through native `errno`, retrievable via `posix_errno()`.

## Risks
- Flag translation must stay synchronized with `stat.h`; stale mappings can produce wrong opens without compile-time warnings.
- Availability of flags like `O_DIRECT`, `O_PATH`, or `O_TMPFILE` is platform-sensitive.
- `PSX_O_RDONLY` is defined as zero, so the generic bit-test loop naturally omits it; that is correct only because `flags` starts at zero and `O_RDONLY` is also zero on supported targets.

## Test/build signals
- Tests should cover read-only, write-only, create/truncate, append, and permission-bit combinations.
- Cross-platform builds are important because some `O_*` constants are not universally available.
- A good negative test is an unsupported path or mode combination followed by `posix_errno()`.
