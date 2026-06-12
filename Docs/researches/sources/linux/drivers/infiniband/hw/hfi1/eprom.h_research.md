# Research: sources/linux/drivers/infiniband/hw/hfi1/eprom.h

## Purpose

This header declares the HFI1 EPROM initialization and platform-configuration read interfaces.

## Important APIs/Data Structures

- Forward declaration: `struct hfi1_devdata`.
- `eprom_init(struct hfi1_devdata *dd)` initializes EPROM controller access for a device.
- `eprom_read_platform_config(struct hfi1_devdata *dd, void **buf_ret, u32 *size_ret)` returns an allocated platform configuration buffer and its size.

## Control Flow

There is no runtime flow in the header. Device setup calls `eprom_init()`, and later platform configuration loading calls `eprom_read_platform_config()` if EPROM is available.

## Dependencies

- Uses `u32` from kernel integer types through including contexts.
- Pairs with `eprom.c`.

## Integration Points

- Platform configuration readers can combine this EPROM source with EFI-variable sources.
- The API hides controller format details from callers, exposing only buffer and size.

## Risks

- The buffer ownership contract is implicit: callers must free successful `buf_ret` allocations.
- Callers must handle unavailable EPROMs and format errors distinctly if fallback behavior matters.

## Test/Build Signals

- Build signal is successful compilation of HFI1 setup and platform configuration code.
- Runtime signal is correct return status and non-empty buffer when EPROM platform configuration exists.
