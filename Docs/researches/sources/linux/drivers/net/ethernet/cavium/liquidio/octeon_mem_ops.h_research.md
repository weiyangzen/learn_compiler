# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.h

## Purpose

This header declares the LiquidIO PCI BAR1 memory access API used to read and write Octeon core memory from the host driver.

## Important APIs/Data Structures

- `octeon_read_device_mem64()` reads a 64-bit core-memory value and returns it in CPU endianness.
- `octeon_read_device_mem32()` reads a 32-bit core-memory value and returns it in CPU endianness.
- `octeon_write_device_mem32()` writes a 32-bit CPU-endian value to core memory.
- `octeon_pci_read_core_mem()` and `octeon_pci_write_core_mem()` transfer arbitrary byte ranges between host memory and Octeon memory.

## Control Flow

- Callers pass an `octeon_device`, a core-memory address, and either a value or host buffer.
- The implementation maps the relevant BAR1 window, copies data, handles endian conversion for typed accessors, and restores prior mapping state.
- Multi-byte operations may span multiple BAR1 windows internally.

## Dependencies

- Requires `struct octeon_device` from the LiquidIO device model.
- Implemented by `octeon_mem_ops.c`, which depends on BAR1 callbacks and PCI MMIO mappings established during device initialization.
- Uses Linux fixed-width integer types.

## Integration Points

- Shared by LiquidIO code that needs direct firmware/core memory access, including console and low-level diagnostics.
- Complements higher-level command/response paths by providing direct memory reads/writes when firmware data is exposed in core memory.

## Risks

- No range validation is expressed in the API; callers must ensure core addresses and lengths are valid for the current device.
- The typed helpers imply device values are big-endian in memory; mismatched firmware expectations would produce incorrect values.
- These calls can sleep or spin depending on implementation context, so callers should avoid inappropriate hard interrupt usage.

## Test/Build Signals

- Build signal: users include this header and link to exported GPL symbols from `octeon_mem_ops.c`.
- Runtime signal: successful read/write/readback of known device memory values validates BAR1 setup.
- Failure signal: invalid BAR1 mapping callbacks or missing PCI BAR setup will surface as bad MMIO access or incorrect data.
