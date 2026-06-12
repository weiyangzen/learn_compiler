# Research: sources/linux/tools/perf/arch/s390/util/header.c

## Purpose
- Builds s390 CPU identification strings from `/proc/sysinfo` and optional CPU-MF service-level metadata.

## Important APIs/Data Structures
- `get_cpuid()` formats manufacturer, type, model, and optionally CPU-MF version/authorization.
- `get_cpuid_str()` allocates a 128-byte buffer and returns the CPU ID string.
- Constants name the parsed sysinfo and service-level keys.

## Control Flow
- The function scans `/proc/sysinfo` for manufacturer, type, and model, then optionally scans `/proc/service_levels` for CPU-MF details.
- It formats either a three-field or five-field comma-separated ID and reports `ENOBUFS` on truncation.

## Dependencies
- Depends on s390 procfs files `/proc/sysinfo` and `/proc/service_levels`.
- Uses libc tokenization, allocation, and perf header interfaces.

## Integration Points
- Feeds perf.data CPU header metadata and PMU event matching on s390.
- Includes CPU-MF version/authorization when available so counter facility capabilities can be distinguished.

## Risks
- Parsing is sensitive to procfs line labels and whitespace.
- `/proc/service_levels` is optional on some guests, so consumers must tolerate shorter IDs.
- Fixed local buffers bound manufacturer/type/model/service fields.

## Test/Build Signals
- Build signal is successful s390 perf compilation.
- Runtime signal is a comma-separated s390 CPU ID string in perf headers.
