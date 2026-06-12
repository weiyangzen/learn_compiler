# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/ring.h

## Purpose
- This header defines the v2 descriptor format, DMA register offsets, descriptor field positions, status bits, ring metadata structures, and ring helper prototypes.
- It is the shared descriptor contract between ring setup and the TX/RX datapath.

## Important APIs/Data Structures
- `struct xge_raw_desc` models the 64-byte hardware descriptor as eight little-endian 64-bit words.
- `struct pkt_info` tracks the SKB, DMA address, and coherent packet buffer associated with a descriptor slot.
- `struct xge_desc_ring` stores netdev, DMA address, head/tail indexes, descriptor memory, and per-slot packet info.
- Inline helpers `xge_set_desc_bits()` and `xge_get_desc_bits()` back `SET_BITS` and `GET_BITS` field macros.

## Control Flow
- The header itself is declarative; `main.c` and `ring.c` use the descriptor fields to mark slots empty/owned, encode packet address/size, track next descriptors, and read TX/RX packet counts.
- TX and RX paths interpret the `E`, `D`, `PKT_ADDR*`, `PKT_SIZE`, and next-descriptor fields according to definitions here.

## Dependencies
- Requires Linux endian, DMA, SKB, netdev, and bit macro definitions through `main.h`.
- Paired with `ring.c` for descriptor initialization and with `main.c` for runtime descriptor processing.

## Integration Points
- The constants define how `main.c` maps SKBs to descriptors and how `ring.c` links descriptor memory for hardware DMA.
- Interrupt constants in this header are used by `xge_intr_enable()` and status polling in the datapath.

## Risks
- The field widths and positions are hardware ABI; errors cause DMA to read the wrong addresses or packet lengths.
- `head` and `tail` are `u8`, matching 256 descriptors; increasing descriptor count would require widening or careful wrap review.

## Test/Build Signals
- Build signal is successful use of `GET_BITS`/`SET_BITS` across `main.c` and `ring.c`.
- Runtime signal is stable descriptor ownership transitions under TX/RX traffic.
