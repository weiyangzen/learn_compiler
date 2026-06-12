# Research: sources/linux/tools/power/cpupower/debug/kernel/cpufreq-test_tsc.c

## Purpose

`cpufreq-test_tsc.c` is a kernel test module that compares ACPI PM timer deltas with TSC deltas around delays to detect cpufreq-related TSC delay issues.

## Important APIs and Data Structures

It defines module init/exit functions, global `pm_tmr_ioport`, helper `read_pmtmr()`, and uses `acpi_gbl_FADT`, `inl()`, `rdtsc()`, `mdelay()`, and kernel logging.

## Control Flow

Module init discovers the ACPI PM timer I/O port from FADT fields, repeatedly delays 100 ms, reads PM timer and TSC before/after, logs deltas, and returns `-ENODEV` intentionally so the module does not remain loaded. Exit is a no-op.

## Dependencies

It depends on ACPI, x86 I/O port access, TSC support, kernel module infrastructure, and boot/runtime conditions described in the source comments.

## Integration Points

The debug kernel Makefile builds it as an external module for manual cpufreq transition validation.

## Risks

It is diagnostic-only and intentionally fails module load. It relies on global ACPI state and legacy timer assumptions; misuse on unsupported systems yields no useful result.

## Test and Build Signals

Signals include kernel build success, dmesg output with `diff_pmtmr` and `diff_tsc`, and comparable PM timer deltas before and after frequency changes.
