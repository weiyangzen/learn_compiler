# Research: sources/linux/tools/perf/arch/riscv/util/header.c

## Purpose
- Builds RISC-V CPU ID strings for perf headers from machine vendor, architecture, and implementation IDs in `/proc/cpuinfo`.

## Important APIs/Data Structures
- `get_cpuid()` copies the formatted CPU ID into a caller buffer.
- `get_cpuid_str()` returns an allocated CPU ID string.
- `_get_cpuid()` combines `mvendorid`, `marchid`, and `mimpid` as `vendor-arch-impl`.
- `_get_field()` extracts the last space-delimited field from a cpuinfo line.

## Control Flow
- The parser scans `/proc/cpuinfo` until all three required fields are captured, then formats them with hyphen separators.
- `get_cpuid()` checks the caller buffer size, copies the ID, frees the temporary string, and returns status.

## Dependencies
- Depends on `/proc/cpuinfo` exposing `mvendorid`, `marchid`, and `mimpid`.
- Uses perf header/debug helpers and libc allocation/string APIs.

## Integration Points
- Feeds perf.data CPU ID metadata and PMU event-map matching on RISC-V.
- Implements the architecture header hook consumed by generic perf code.

## Risks
- If `_get_cpuid()` returns NULL, `get_cpuid()` calls `strlen(cpuid)`, which is fragile for missing cpuinfo fields.
- Parsing depends on field layout and may fail on kernels or platforms with different cpuinfo formatting.

## Test/Build Signals
- Build signal is successful RISC-V perf compilation.
- Runtime signal is a CPU ID string like `mvendorid-marchid-mimpid` appearing in perf headers.
