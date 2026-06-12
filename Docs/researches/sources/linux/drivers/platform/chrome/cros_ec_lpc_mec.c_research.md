# Research: sources/linux/drivers/platform/chrome/cros_ec_lpc_mec.c

## Purpose
This file implements Microchip EC (MEC) Embedded Memory Interface access helpers for the ChromeOS EC LPC transport. It provides byte-range read/write through the MEC EMI I/O window with optional ACPI AML mutex coordination.

## Important APIs/Data Structures
Global state stores the EMI base/end range and optional `aml_mutex`. `io_mutex` protects EMI access when no AML mutex is configured. Public functions are `cros_ec_lpc_mec_init()`, `cros_ec_lpc_mec_acpi_mutex()`, `cros_ec_lpc_mec_in_range()`, and `cros_ec_lpc_io_bytes_mec()`.

## Control Flow
`cros_ec_lpc_mec_init()` records the EMI window. `cros_ec_lpc_mec_acpi_mutex()` resolves an AML mutex handle from an ACPI device. `cros_ec_lpc_mec_in_range()` determines whether a requested EC offset falls inside the MEC window and rejects partial overlap. `cros_ec_lpc_io_bytes_mec()` chooses byte or long auto-increment access based on alignment and length, acquires the mutex, writes the EMI address, loops over data registers B0-B3 reading or writing bytes, updates checksum, handles alignment boundaries, releases the mutex, and returns the checksum or error.

## Dependencies
The helper depends on I/O port accessors, ACPI mutex APIs, kernel mutexes, delay/error types, and register macros/enums from `cros_ec_lpc_mec.h`.

## Integration Points
`cros_ec_lpc.c` initializes this helper and calls it from MEC-specific read/write function pointers when an EC address falls in the MEC EMI range. Framework laptop quirks can configure an AML mutex to coordinate with firmware access.

## Risks
The EMI range and AML mutex are global, so multiple LPC MEC devices would share state. `cros_ec_lpc_io_bytes_mec()` returns 0 if the window is uninitialized after warning, which can look like a valid checksum to callers. Misaligned writes require special access-mode switching because writing B3 flushes data, making boundary handling sensitive.

## Test/Build Signals
This file is built as part of the `cros_ec_lpcs` composite object under `CONFIG_CROS_EC_LPC`. Runtime tests should include aligned and misaligned reads/writes, zero-length access, range rejection, AML mutex acquisition failure, and fallback to normal LPC access outside the MEC window.
