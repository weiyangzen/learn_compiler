# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_main.h

## Purpose

This header collects common LiquidIO driver definitions used across host-driver source files. It provides shared private structures, PCI BAR mapping helpers, soft-command wait semantics, byte-swap helpers, BQL hooks, and alignment macros.

## Important APIs/Data Structures

- `struct octeon_device_priv` stores device tasklet/NAPI context for a LiquidIO device.
- `struct octnet_buf_free_info` is the Tx completion context tying a packet to its `lio`, `sk_buff`, optional gather list, DMA pointer, and piggybacked soft command.
- Declared BQL helpers report sent bytes and completed Tx bytes/packets.
- `octeon_map_pci_barx()` and `octeon_unmap_pci_barx()` request, map, unmap, and release PCI BAR regions.
- `wait_for_sc_completion_timeout()` centralizes blocking waits for soft-command completions and maps timeout/interruption/fatal timeout to errno values.

## Control Flow

- Device initialization maps PCI BARs through `octeon_map_pci_barx()`, storing physical start, length, mapped length, and virtual address in `oct->mmio`.
- Device cleanup calls `octeon_unmap_pci_barx()` to release mappings and regions.
- Soft-command callers submit a command, then call `wait_for_sc_completion_timeout()`. The wait returns success when response processing completes the command, or marks `caller_is_done` on timeout/interruption/fatal timeout.
- `octeon_swap_8B_data()` converts arrays of 64-bit command words to big-endian form before firmware-visible submission.

## Dependencies

- Uses kernel PCI, MMIO, completion, signal-aware scheduler, and endian APIs.
- Depends on LiquidIO types such as `struct octeon_device`, `struct octeon_soft_command`, `struct octeon_droq`, `struct lio`, and `struct octnic_gather`.
- BQL functions integrate with Linux netdev queue accounting but are implemented elsewhere.

## Integration Points

- Request manager and NIC control code rely on the soft-command wait helper for synchronous command completion.
- PCI BAR helpers are shared by chip-specific device setup code.
- Tx completion code uses `struct octnet_buf_free_info` to free SKBs, gather descriptors, DMA mappings, and piggybacked commands.
- VF MAC-change and RX OOM scheduling declarations connect mailbox and network paths to higher-level LiquidIO routines.

## Risks

- BAR indexes are translated as `baridx * 2`, reflecting this device's BAR layout; misuse with an ordinary PCI BAR index would request the wrong region.
- Soft-command wait ownership is intentionally split with `caller_is_done`; changing it risks races between waiting callers and response-list cleanup.
- `wait_for_completion_interruptible_timeout()` can return due to signals, and callers must handle partially owned command buffers correctly.
- Alignment macros mask to 32-bit constants, so they are suitable for expected driver sizes but should not be reused blindly for arbitrary 64-bit sizes.

## Test/Build Signals

- Build signal: files including this header must have definitions for LiquidIO device and soft-command types already visible through their include chain.
- Runtime signal: successful BAR mapping logs and functioning soft-command completions demonstrate core setup health.
- Failure signal: `pci_request_region` or `ioremap` errors, soft-command `-ETIME`, `-EINTR`, or `-EBUSY` indicate initialization or firmware-response problems.
