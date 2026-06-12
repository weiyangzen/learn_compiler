# Research: sources/linux/drivers/platform/chrome/cros_ec_lpc_mec.h

## Purpose
This header declares the Microchip EC EMI access contract used by the ChromeOS EC LPC transport and its MEC helper implementation.

## Important APIs/Data Structures
`enum cros_ec_lpc_mec_emi_access_mode` defines byte, word, long, and long-auto-increment access encodings. `enum cros_ec_lpc_mec_io_type` selects read or write. Register macros compute EMI host, EC address, and data port offsets from a base. Function declarations expose MEC initialization, optional ACPI mutex lookup, range checking, and read/write byte transfer.

## Control Flow
The LPC transport includes this header, initializes the EMI range with `cros_ec_lpc_mec_init()`, optionally sets an AML mutex with `cros_ec_lpc_mec_acpi_mutex()`, checks ranges with `cros_ec_lpc_mec_in_range()`, and dispatches in-range data movement to `cros_ec_lpc_io_bytes_mec()`.

## Dependencies
The header includes `linux/acpi.h` for `struct acpi_device` and ACPI handle types used by the mutex helper. It is implemented by `cros_ec_lpc_mec.c` and consumed by `cros_ec_lpc.c`.

## Integration Points
It is part of the `cros_ec_lpcs` composite build. The register macros encode the MEC EMI I/O layout expected by Microchip EC hardware.

## Risks
The API exposes global initialization semantics rather than per-device state. Callers must not invoke range or I/O helpers before initialization. The offset/length contract rejects partial overlap, so caller offset translation must be correct.

## Test/Build Signals
Compile coverage comes from the LPC composite object. Runtime validation is indirect through Chrome EC LPC transfers on MEC hardware and through range/locking/error paths in `cros_ec_lpc_mec.c`.
