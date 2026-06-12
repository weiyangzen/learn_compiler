# Research: sources/linux/tools/power/cpupower/debug/i386/centrino-decode.c

## Purpose

`centrino-decode.c` decodes Intel Enhanced SpeedStep Centrino MSR frequency/voltage information, either live from a CPU or from a raw MSR value argument.

## Important APIs and Data Structures

Important constants are `MCPU` and `MSR_IA32_PERF_STATUS`. Helpers are `rdmsr()`, `decode()`, `decode_live()`, and `main()`.

## Control Flow

With no argument it reads CPU0; with a small numeric argument it reads that CPU's `/dev/cpu/N/msr`; with a value greater than or equal to `MCPU` it decodes the argument directly. Decoding extracts multiplier and millivolts from low MSR bits and prints a human-readable result.

## Dependencies

It depends on the Linux msr device driver, `/dev/cpu/*/msr`, root permissions, and POSIX file operations.

## Integration Points

It is built by the i386 and x86_64 debug Makefiles as a standalone diagnostic for old SpeedStep hardware.

## Risks

The CPU limit is fixed at 32, and direct numeric mode is selected by value range rather than an explicit flag. Unsupported hardware or missing msr driver produces only diagnostic text.

## Test and Build Signals

Signals include successful compile, valid decode for a known MSR value, and live read failure/success matching msr device availability.
