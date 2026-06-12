# Research: sources/linux/tools/power/cpupower/lib/acpi_cppc.c

## Purpose

`acpi_cppc.c` reads ACPI Collaborative Processor Performance Control values exposed through per-CPU sysfs files.

## Important APIs and Data Structures

The public API is `acpi_cppc_get_data()`. It maps `enum acpi_cppc_value` indexes to filenames such as `highest_perf`, `lowest_perf`, `nominal_perf`, `lowest_freq`, and `wraparound_time`, using `acpi_cppc_read_file()` as a path helper.

## Control Flow

A caller passes CPU and value enum. The function validates the enum, reads `/sys/devices/system/cpu/cpuN/acpi_cppc/<file>`, parses an unsigned integer with `strtoull()`, and returns zero on invalid input, read failure, parse failure, or range error.

## Dependencies

It depends on `cpupower_read_sysfs()`, constants from `cpupower_intern.h`, and the kernel `acpi_cppc` sysfs interface.

## Integration Points

The cpupower library exposes these values to cpupower commands and language bindings through `acpi_cppc.h`.

## Risks

Zero is both a valid-looking numeric return and the failure sentinel, so callers cannot distinguish missing sysfs from a real zero value. `errno` is not cleared before parsing.

## Test and Build Signals

Signals include successful libcpupower builds, nonzero values on systems exposing ACPI CPPC, and zero returns for unsupported CPUs or enum values.
