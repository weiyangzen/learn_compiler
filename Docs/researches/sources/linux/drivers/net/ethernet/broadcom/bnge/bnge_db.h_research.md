# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_db.h

## Purpose
This header defines BNGE 64-bit doorbell record encoding used by TX, RX, completion, and notification rings. It provides bit positions, doorbell type constants, the per-ring doorbell metadata structure, and helper macros for composing ring indexes with epoch bits.

## Important APIs/Data Structures
- Doorbell fields include epoch, toggle, XID, L2 path, valid bit, and type bits.
- Doorbell types include SQ, SRQ, CQ, CQ arm-all, NQ, and NQ arm.
- `struct bnge_db_info` holds the MMIO doorbell address, precomputed 64-bit key, ring mask, epoch mask, and epoch shift.
- `DB_EPOCH()` computes epoch bits from a producer/consumer index.
- `DB_RING_IDX()` combines masked ring index and epoch fields.

## Control Flow
There is no standalone runtime flow. Ring code fills `bnge_db_info`, and `bnge_db_write()` from `bnge.h` combines `db_key64` with `DB_RING_IDX()` before issuing a 64-bit MMIO doorbell write.

## Dependencies
- Depends on Linux integer and MMIO types through includers.
- Used together with `bnge.h` doorbell write helpers and TX/RX/resource code that configures ring masks and doorbell addresses.

## Integration Points
- Encodes the software-to-hardware notification contract for BNGE queue progress.
- Shared by packet and completion paths that need to notify hardware about producer/consumer index movement.
- Relies on BAR mapping and `db_offset` setup performed by the PCI core/resource code.

## Risks
- Incorrect ring or epoch masks can cause hardware to see stale, wrapped, or out-of-range indexes.
- Doorbell type constants occupy high bits; composing them incorrectly can notify the wrong hardware queue class.
- 64-bit writes must remain atomic relative to hardware expectations, especially on 32-bit systems using the helper in `bnge.h`.

## Test/Build Signals
- Compile-time coverage is through BNGE TX/RX and resource modules including this header.
- Runtime validation includes successful queue bring-up, packet TX/RX progress, completion processing, and absence of stuck rings under wraparound.
