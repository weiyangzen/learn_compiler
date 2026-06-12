# Research: sources/linux/tools/power/cpupower/lib/acpi_cppc.h

## Purpose

`acpi_cppc.h` declares the public libcpupower ACPI CPPC value enumeration and getter.

## Important APIs and Data Structures

`enum acpi_cppc_value` lists performance and frequency attributes from `HIGHEST_PERF` through `WRAPAROUND_TIME`, with `MAX_CPPC_VALUE_FILES` as a bound. The exported function is `acpi_cppc_get_data()`.

## Control Flow

The header has no runtime flow. It defines the enum indexes consumed by `acpi_cppc.c` to select sysfs filenames.

## Dependencies

It is standalone apart from C type support and the implementation file.

## Integration Points

Installed libcpupower users include this header to query ACPI CPPC data without constructing sysfs paths directly.

## Risks

Enum order is part of the implementation contract with the filename table; inserting values requires updating both files in lockstep.

## Test and Build Signals

Signals include public headers installing cleanly and applications compiling calls to `acpi_cppc_get_data()`.
