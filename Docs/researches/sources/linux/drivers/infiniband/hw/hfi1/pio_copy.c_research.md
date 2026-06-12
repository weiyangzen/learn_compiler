# Research: sources/linux/drivers/infiniband/hw/hfi1/pio_copy.c

## Purpose

This file writes packet data into HFI1 PIO MMIO send-buffer memory. It supports both single-shot aligned copies and segmented copies that can merge unaligned fragments while satisfying hardware requirements for SOP addressing, full-QWORD writes, block padding, and context wraparound.

## Important APIs/Data Structures

- `pio_copy()` copies an aligned packet header/payload into a newly allocated `pio_buf` and finishes the buffer.
- `seg_pio_copy_start()` writes the PBC and first segment, preserving dangling bytes in `pbuf->carry`.
- `seg_pio_copy_mid()` appends arbitrary subsequent segments, handling source misalignment and carry-byte merging.
- `seg_pio_copy_end()` flushes remaining carry bytes, pads the final block with zero QWORDs, and completes the buffer.
- `union mix` from `pio.h` is used to address carry data as bytes, dwords, or a qword.
- Constants `SOP_DISTANCE`, `PIO_BLOCK_MASK`, and `PIO_BLOCK_QWS` encode the HFI1 PIO memory layout.

## Control Flow

- `pio_copy()` starts writing at `pbuf->start + SOP_DISTANCE`, writes the PBC first, copies QWORD data until the SOP block ends, drops into normal PIO space, handles a possible wrap at `pbuf->end`, writes any dangling DWORD as a zero-padded QWORD, pads to the next PIO block boundary, then decrements the per-CPU allocation count and re-enables preemption.
- `seg_pio_copy_start()` follows the same SOP/wrap logic for the first bytes but stores residual non-QWORD bytes in `pbuf->carry` and records `pbuf->qw_written`.
- `seg_pio_copy_mid()` first decides whether the new bytes plus carry can fill a QWORD. It aligns the source pointer if needed, writes filled carry, then chooses `mid_copy_mix()` when carry bytes remain or `mid_copy_straight()` when QWORD-aligned copying can proceed directly.
- `mid_copy_mix()` merges carry bytes with aligned source QWORDs using shifts, writes across SOP and wrap boundaries, and updates carry with leftover bytes.
- `seg_pio_copy_end()` computes the final destination from `qw_written`, adjusts for wrap or SOP space, writes any residual carry, pads the block, and releases the buffer accounting.

## Dependencies

- `struct pio_buf`, `union mix`, and PIO constants from `pio.h` via `hfi.h`.
- Linux MMIO `writeq()` semantics and HFI1 PIO memory layout.
- `sc_buffer_alloc()` from `pio.c` establishes `pbuf->start`, `pbuf->end`, `pbuf->sc`, and preemption/accounting state that these functions complete.

## Integration Points

- Verbs PIO send code uses `pio_copy()` for aligned contiguous packets and segmented copy functions for headers plus SGEs and padding.
- The PIO allocation path relies on these routines to call `this_cpu_dec(*pbuf->sc->buffers_allocated)` and `preempt_enable()` exactly once per allocated buffer.
- Hardware PIO semantics require the first block to be written through SOP space and all packet space to be padded to full PIO blocks.

## Risks

- Pointer arithmetic crosses three coordinate systems: SOP space, normal PIO space, and wrapped context space. Small mistakes can write to the wrong MMIO address.
- Segmented copy correctness depends on `carry_bytes` always matching valid low bytes in `carry` and unused bytes being zeroed.
- `from` may be unaligned in middle segments; direct `u64 *` reads are only used after alignment handling.
- Buffer completion balances preemption state from allocation. Returning early after an allocation without reaching the end function would leak accounting and preemption state.
- Writes must be full QWORDs and final blocks must be padded; hardware may reject or mis-send partial or unpadded buffers.

## Test/Build Signals

- Build signal: prototypes must match `pio.h` and call sites in verbs send code.
- Runtime signal: PIO sends with aligned payloads, unaligned SGEs, tiny fragments, and packets that wrap the context should all transmit without PIO fill errors.
- Accounting signal: `buffers_allocated` should return to zero after sends complete or contexts restart.
- Error signal: malformed copy logic can surface as credit returns with `PRC_FILL_ERR`, PBC errors, or context halts.
