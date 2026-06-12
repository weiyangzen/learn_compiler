# Research: sources/linux/tools/perf/arch/arm64/util/header.c

## Purpose
- Reads and compares arm64 CPU identification strings for perf header metadata and PMU event-map matching.

## Important APIs/Data Structures
- `get_cpuid()` reads `midr_el1` for a requested CPU or the first online CPU that succeeds.
- `get_cpuid_str()` allocates and returns the MIDR string for a CPU.
- `strcmp_cpuid_str()` compares CPU part identity while treating MIDR variant/revision as a minimum-version check.
- `MIDR_REVISION_MASK` and `MIDR_VARIANT_MASK` isolate Arm revision fields.

## Control Flow
- `_get_cpuid()` builds the sysfs path for `cpuN/regs/identification/midr_el1`, opens it, and reads a fixed-size MIDR string.
- `get_cpuid()` handles either an explicit CPU or iterates online CPUs until a read succeeds.
- `strcmp_cpuid_str()` first compares MIDR fields excluding revision and variant, then accepts equal or newer variants/revisions for the same CPU part.

## Dependencies
- Depends on sysfs being mounted and exposing arm64 CPU identification registers.
- Uses perf CPU maps, field extraction helpers, debug logging, and header interfaces.

## Integration Points
- Feeds perf.data CPU headers and PMU event-map CPU matching.
- Used by Arm SPE metadata code when recording per-CPU MIDR values.

## Risks
- The CPU map allocated by `get_cpuid()` is not released on the success path in this file, so repeated calls can leak unless the surrounding code changed elsewhere.
- Fixed `MIDR_SIZE` assumptions can truncate if sysfs formatting changes.
- Version comparison treats variant/revision as ordered semver-like fields, which must match Arm MIDR semantics.

## Test/Build Signals
- Build signal is successful arm64 perf compilation with cpumap and sysfs helpers.
- Runtime signal is a populated CPU ID in perf headers and successful PMU event-map matching on arm64.
- Debug output reports file-open or read failures for missing MIDR sysfs files.
