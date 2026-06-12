# Research: sources/linux/tools/perf/arch/loongarch/util/header.c

## Purpose
- Builds LoongArch CPU ID strings for perf headers from `/proc/cpuinfo` model information.

## Important APIs/Data Structures
- `get_cpuid()` copies the detected model name into a caller-supplied buffer.
- `get_cpuid_str()` returns an allocated CPU ID string.
- `_get_field()` extracts the last space-delimited field from a matching `/proc/cpuinfo` line.
- `_get_cpuid()` scans for `Model Name` and formats the model as the CPU ID.

## Control Flow
- The helper opens `/proc/cpuinfo`, scans line by line until `Model Name`, extracts the field, and returns an allocated copy.
- `get_cpuid()` reports `EINVAL` when no ID is found and `ENOBUFS` when the caller buffer is too small.

## Dependencies
- Depends on Linux `/proc/cpuinfo` exposing `Model Name` in the expected format.
- Uses perf header/debug helpers and libc allocation/string APIs.

## Integration Points
- Feeds perf.data header CPU identification and event-map selection for LoongArch.
- Implements the architecture hook declared by perf header utilities.

## Risks
- Parsing takes the text after the last space, so model names with embedded spaces could be truncated.
- The buffer-size check uses `strlen(cpuid)` and may not reserve explicit space for the terminating NUL.

## Test/Build Signals
- Build signal is successful LoongArch perf compilation.
- Runtime signal is a non-empty CPU ID string in perf headers on LoongArch systems.
