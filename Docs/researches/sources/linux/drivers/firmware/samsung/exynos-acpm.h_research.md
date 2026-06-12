# Research: sources/linux/drivers/firmware/samsung/exynos-acpm.h

## Purpose
This private header defines the core ACPM transfer structure and declares the transfer function shared by Samsung ACPM helper implementations.

## Important APIs/Data Structures
`struct acpm_xfer` describes one ACPM message: TX data pointer/count, optional RX data pointer/count, and ACPM channel ID. `struct acpm_handle` is forward declared. `acpm_do_xfer()` is declared as the synchronous transfer entry point.

## Control Flow
The header has no executable control flow. It establishes the contract that helper files follow when preparing commands for the core queue/mailbox implementation.

## Dependencies
The header relies on Linux integer types from includers and the private ACPM core implementation. It is included by `exynos-acpm.c`, `exynos-acpm-dvfs.c`, and `exynos-acpm-pmic.c`.

## Integration Points
DVFS and PMIC helpers use `struct acpm_xfer` to call into the core protocol. Public client drivers normally interact with operation tables exposed by the ACPM protocol public header, while this private header connects the composite object's internal pieces.

## Risks
The transfer structure stores raw pointers and counts; the core must validate counts against channel message length. Helpers commonly use the same command array for TX and RX, so callers must not treat TX command contents as immutable after `acpm_do_xfer()`.

## Test/Build Signals
Build signal is consistent compilation of all ACPM implementation files. Runtime validation is indirect through successful helper transfers and correct response copying into `rxd` buffers.
