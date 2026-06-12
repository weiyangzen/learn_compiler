# Research: sources/linux/drivers/reset/reset-k230.c

## Purpose
This file implements the Canaan K230 reset management module. It handles several reset types with different auto-clear, write-enable, done-bit, active-low, and timing semantics.

## Important APIs/data structures
`enum k230_rst_type` distinguishes CPU0, CPU1, flush, hardware-done, and software-done reset styles. `struct k230_rst_map` maps reset IDs to register offset, type, done bit, and reset bit. `struct k230_rst` stores MMIO base, spinlock, and `reset_controller_dev`.

## Control flow
Probe maps the reset register block, initializes the lock, exposes all entries in `k230_resets[]`, and registers the controller. Helpers update reset bits under spinlock, clear done bits, and poll for done. Assert/deassert support only manual CPU1 and SW_DONE-style lines. `.reset` handles CPU0, flush, HW_DONE, CPU1, and SW_DONE with type-specific polling and delays.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, polling helpers, delay helpers, spinlocks, and reset-controller APIs plus K230 reset binding IDs.

## Integration points
The OF compatible is `canaan,k230-rst`. Consumers use IDs from `dt-bindings/reset/canaan,k230-rst.h`.

## Risks
Reset timing is safety-critical; the driver relies on conservative fixed delays because done bits do not fully describe reset-removal timing. Several reset types intentionally return `-EOPNOTSUPP` for assert/deassert. Active-low handling differs for `RST_SPI2AXI`.

## Test/build signals
Built by `CONFIG_RESET_K230`. Runtime success requires the MMIO resource and done-bit polling to complete for auto-clear reset types.
