# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/common.h

## Purpose
This header defines shared RVU AF constants and small helper structures used across Marvell OcteonTX2/CN10K/CN20K networking blocks. It covers queue sizing, admin queue memory allocation, NPA/NIX context response wrappers, NIX scheduler and action constants, link/channel numbering, RSS limits, and NDC identifiers.

## Important APIs and Data Structures
- Queue-size constants `Q_SIZE_*`, `Q_COUNT()`, and `Q_SIZE()` encode hardware queue size exponents and entry counts.
- `struct qmem` describes DMA-backed queue memory with base pointer, IOVA, allocation size, entry size, alignment offset, and queue size.
- `qmem_alloc()` allocates cacheline-aligned contiguous DMA queue memory and adjusts `base`/`iova` after alignment.
- `qmem_free()` releases the original unaligned DMA allocation using stored alignment offsets.
- `struct admin_queue` groups instruction/result queue memory and a spinlock for serialized enqueue.
- NPA response wrappers `struct npa_aq_aura_res` and `struct npa_aq_pool_res` hold AQ result headers, context data, and masks.
- NIX constants define scheduler levels, default round-robin quantum/priority, link types, frame-size limits, RX/TX action opcodes, interface identifiers, link/channel mapping macros, LSO format indexes, RSS group limits, and NDC port/cache identifiers.

## Control Flow
The only executable logic is in `qmem_alloc()` and `qmem_free()`. Allocation rejects zero queue size, allocates a `struct qmem` with device-managed memory, allocates DMA memory sized as entries plus alignment slack, computes a 128-byte aligned IOVA/base pair, and stores the alignment delta for later free. Freeing checks for null, releases the original DMA allocation by subtracting the saved alignment, then frees the `struct qmem`.

## Dependencies
The header includes `rvu_struct.h` for hardware context structures referenced by NPA response wrappers. It relies on kernel device-managed allocation, DMA allocation APIs, `GFP_KERNEL`, `DMA_ATTR_FORCE_CONTIGUOUS`, `ALIGN()`, `ilog2()`, spinlocks, and fixed-width types.

## Integration Points
Admin queue setup code for NPA/NIX and other RVU blocks uses `qmem_alloc()` and `struct admin_queue`. NIX/NPA handlers and mailbox payload definitions use the action, interface, scheduler, link, channel, RSS, and frame-size constants. `mbox.h` includes this header and exports many of its constants through mailbox ABI fields.

## Risks
- `qmem_alloc()` mutates `qmem->base` after allocation; every free path must use the saved alignment delta exactly as `qmem_free()` does.
- `Q_SIZE(x, n)` assumes `x` is a power-of-four-scaled queue count and that `ilog2(x) >= n`; invalid inputs can produce nonsensical sizes.
- Link/channel constants are hardware ABI; changes can break packet steering, channel programming, and RSS/default MCAM rules.
- Frame-size constants differ by link type, so callers must choose the correct NIC/SDP/LBK limits.

## Test/Build Signals
Build success validates shared type availability. Runtime signals include successful AQ memory allocation/free, NPA/NIX LF bring-up, correct scheduler configuration, valid channel/link mapping for CGX/LBK/SDP/CPT, and RSS/default-action behavior matching hardware expectations.
