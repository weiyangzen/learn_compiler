# Research: sources/linux/tools/perf/perf-read-vdso.c

## Purpose

`perf-read-vdso.c` is a small helper program that writes the current process's `[vdso]` mapping bytes to stdout. Perf can use this to capture or inspect the vDSO image visible to the running process.

## Important APIs/Data Structures

- `VDSO__MAP_NAME` is the target mapping name, `[vdso]`.
- The file includes `util/find-map.c` directly to get `find_map()`.
- `main()` uses `find_map(&start, &end, VDSO__MAP_NAME)`, computes `size = end - start`, writes the bytes with `fwrite()`, flushes stdout, and returns status.

## Control Flow

At startup, the helper searches the process maps for `[vdso]`. If not found, it exits with status 1. Otherwise it repeatedly writes the mapping range to stdout until all bytes are emitted, failing if `fwrite()` returns zero or `fflush()` fails.

## Dependencies

- Depends on `util/find-map.c` and its map-parsing implementation.
- Uses stdio and string headers.
- Requires the process to have a `[vdso]` mapping.

## Integration Points

- Built as a perf helper utility for reading vDSO bytes.
- Shares `find_map()` logic with perf's vDSO support, avoiding a duplicate local parser.
- Designed for pipelines or callers that consume raw binary stdout.

## Risks

- Including a `.c` file directly couples this helper to implementation details of `util/find-map.c`.
- `start` is a `void *`; pointer arithmetic on `void *` is a compiler extension relied on by this code.
- Output is raw binary, so accidental terminal use can produce unreadable output.

## Test/Build Signals

- Running the helper and redirecting stdout should produce a non-empty binary file on systems with a vDSO.
- Exit status 1 indicates no mapping or write/flush failure.
- Build failures point to drift in `find_map()` signature or compiler support for the pointer arithmetic extension.
