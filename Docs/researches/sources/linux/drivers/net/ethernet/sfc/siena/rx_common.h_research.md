# Research: sources/linux/drivers/net/ethernet/sfc/siena/rx_common.h

## Purpose
`rx_common.h` declares shared RX infrastructure and small RX inline helpers for the Siena driver. It is the interface between NIC-specific RX event code, common RX queue management, packet delivery, filters, RFS, and the RX datapath.

## Important APIs/Data Structures
- Constants define preferred refill batch size, maximum fragments per packet, and 10G recycle ring size.
- `efx_rx_buf_va()` returns the virtual address for an RX buffer's current page offset.
- `efx_rx_buf_hash()` reads the RX prefix flow hash, handling efficient and non-efficient unaligned access platforms.
- Lifecycle declarations cover probe/init/fini/remove of RX queues.
- Recycle/free/refill declarations cover slow fill, page recycling, packet discard, DMA sync, free buffers, page split configuration, and descriptor push.
- Packet/filter declarations cover GRO delivery, RSS default indirection, filter recipient/equality/hash, optional RFS functions, and filter table probe/remove.

## Control Flow
The header's inline control flow is limited to address/hash extraction and DMA sync. `efx_rx_buf_hash()` selects either a direct unaligned little-endian load or byte assembly depending on architecture support. `efx_sync_rx_buffer()` syncs a DMA buffer for CPU access before payload processing.

## Dependencies
- Relies on `EFX_MAX_FRAME_LEN`, `EFX_MAX_MTU`, `EFX_RX_USR_BUF_SIZE`, and RX structures from `net_driver.h`.
- Uses Linux DMA sync APIs through `efx->pci_dev`.
- Optional declarations depend on `CONFIG_RFS_ACCEL`.

## Integration Points
- `rx.c` includes this header for buffer address/hash, DMA sync, free/recycle, and GRO helpers.
- `rx_common.c` implements the declarations.
- NIC-specific event code calls declared RX packet/refill/filter helpers.
- Filter and RFS code use declared spec helpers for matching and hashing.

## Risks
- Hash and timestamp/prefix offsets are configured elsewhere; incorrect offsets make `efx_rx_buf_hash()` read the wrong bytes.
- DMA sync length must match the buffer portion that hardware wrote.
- `EFX_RX_MAX_FRAGS` derives from maximum frame length and buffer size; changes to RX buffer sizing alter packet validation limits.

## Test/Build Signals
- Build success confirms declarations match `rx_common.c` and `rx.c`.
- Runtime signals include correct RX hash reporting, no DMA coherency issues, working RX queue lifecycle, packet discard/free without leaks, and optional RFS build coverage.
