# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/pio.h

## Purpose
This header defines b43legacy PIO register offsets, control bits, queue sizing constants, queue/cache structures, inline MMIO helpers, and build-time stubs for configurations without PIO support.

## Important APIs/Data Structures
Key data structures are `struct b43legacy_pio_txpacket`, which stores the owning queue, skb, and list node, and `struct b43legacy_pioqueue`, which stores MMIO base, queue state, device FIFO accounting, three packet lists, tasklet, and a fixed packet cache. Public functions are declared for PIO lifecycle, TX, TX status, RX, hardware suspend/resume, and software freeze/thaw.

## Control Flow
When `CONFIG_B43LEGACY_PIO` is enabled, callers use the real functions implemented in `pio.c`. When it is disabled, inline stubs compile callers but perform no work and return success for init/TX. `b43legacy_pio_read` and `b43legacy_pio_write` compute register addresses from the queue MMIO base plus PIO offsets.

## Dependencies
The header includes `b43legacy.h`, Linux interrupt/tasklet support, list primitives, and skbuff definitions. It also depends on `struct b43legacy_txstatus` and `struct b43legacy_wldev` definitions available through the driver headers.

## Integration Points
`xmit.c` and main driver code use this interface to select PIO behavior as an alternative to DMA. Queue constants define assumptions used by `pio.c` cookie indexing and FIFO accounting.

## Risks
The disabled stubs returning success can hide accidental PIO calls in a non-PIO build if higher-level code does not also gate behavior. The packet cache has 256 entries while cookies reserve 12 low bits, so index calculations must remain tied to `B43legacy_PIO_MAXTXPACKETS`. Register bit definitions are hardware contracts.

## Test/Build Signals
Compile with and without `CONFIG_B43LEGACY_PIO`. Enabled builds should validate queue structure users, while disabled builds should confirm all PIO references compile through stubs and higher-level code avoids depending on real PIO state.
