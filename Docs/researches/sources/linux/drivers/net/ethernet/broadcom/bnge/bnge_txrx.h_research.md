# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_txrx.h

## Purpose

`bnge_txrx.h` is the TX/RX fast-path interface header for the Broadcom `bnge` Ethernet driver. It provides inline helpers and macros for descriptor ring arithmetic, doorbell writes, completion validity checks, TX opaque encoding/decoding, RX metadata extraction, and public function declarations implemented by `bnge_txrx.c`.

The header keeps low-level descriptor mechanics close to the packet path while exposing only a small API surface: interrupt handling, transmit, RX buffer reuse, NAPI polling, and feature validation.

## Important APIs and Data Structures

- `bnge_tx_avail()` calculates available TX descriptors from `tx_prod`, `tx_cons`, `bn->tx_ring_size`, and `bn->tx_ring_mask`. It uses `READ_ONCE()` for producer/consumer sampling.
- `bnge_writeq_relaxed()` abstracts 64-bit relaxed MMIO writes. On 32-bit platforms it serializes split `lo_hi_writeq_relaxed()` with `bd->db_lock`; otherwise it calls `writeq_relaxed()`.
- `bnge_db_write_relaxed()` writes a ring doorbell with `db_key64`, the encoded ring index, and the doorbell MMIO address.
- TX opaque macros encode completion metadata:
  - `SET_TX_OPAQUE()` packs the NAPI TX ring index, descriptor count, and masked producer index.
  - `TX_OPAQUE_IDX()`, `TX_OPAQUE_RING()`, and `TX_OPAQUE_BDS()` decode those fields.
  - `TX_OPAQUE_PROD()` reconstructs the expected post-packet producer from an opaque completion.
- Descriptor count and limits:
  - `TX_BD_CNT()` formats a TX BD count field.
  - `TX_MAX_BD_CNT` caps packet descriptors at 32.
  - `TX_MAX_FRAGS` reserves room for the mandatory long BD and extension BD.
  - `BNGE_MIN_TX_DESC_CNT` defines the minimum TX descriptor count for `MAX_SKB_FRAGS + 1` data areas with the extra long BD.
- Ring addressing macros split logical indexes into page/ring and descriptor slot indexes:
  - RX: `RX_RING()`, `RX_AGG_RING()`, `RX_IDX()`, `RING_RX()`, `NEXT_RX()`, `RING_RX_AGG()`, `NEXT_RX_AGG()`.
  - TX: `TX_RING()`, `TX_IDX()`, `TX_RING()`, `SW_TX_RING()`, `NEXT_TX()`.
  - Completion queues: `CP_RING()`, `CP_IDX()`, `ADV_RAW_CMP()`, `NEXT_RAW_CMP()`, `RING_CMP()`, `NEXT_CMP()`.
- Completion validity macros compare hardware valid bits against the raw consumer toggle bit:
  - `TX_CMP_VALID()`
  - `RX_CMP_VALID()`
  - `RX_AGG_CMP_VALID()`
  - `NQ_CMP_VALID()`
- Completion decode macros include `TX_CMP_TYPE()`, `RX_CMP_TYPE()`, `RX_CMP_ITYPES()`, and `RX_CMP_CFA_CODE()`.
- Public declarations are `bnge_msix()`, `bnge_start_xmit()`, `bnge_reuse_rx_data()`, `bnge_napi_poll()`, and `bnge_features_check()`.

## Control Flow

The header itself does not own high-level control flow, but its helpers shape the runtime flow in `bnge_txrx.c`:

1. TX submission calls `bnge_tx_avail()` to decide whether a TX queue has room, uses `TX_RING()`/`TX_IDX()` to address descriptor pages, uses `SET_TX_OPAQUE()` to tag the first descriptor, advances with `NEXT_TX()`, and eventually writes the TX doorbell through doorbell helpers in the included driver headers.
2. TX completion polling calls `TX_CMP_VALID()` before reading a completion, decodes the type with `TX_CMP_TYPE()`, decodes the opaque packet identity with `TX_OPAQUE_*()`, and derives the hardware consumer with `TX_OPAQUE_PROD()` for ordinary TX completions.
3. RX completion polling calls `RX_CMP_VALID()` and `RX_CMP_TYPE()` before consuming RX entries, uses RX ring macros to validate and advance head/aggregate indexes, and uses aggregate completion validation before attaching fragments.
4. Notification queue polling calls `NQ_CMP_VALID()` to decide whether more NQ entries are available.
5. Completion queue progression uses raw counters and ring-masked counters separately: `ADV_RAW_CMP()` and `NEXT_RAW_CMP()` preserve the validity-toggle bit, while `RING_CMP()` maps a raw counter into the hardware ring address space.

## Dependencies

- `linux/bnge/hsi.h` supplies descriptor structures, completion structures, DB encoding, and bit masks used by the macros.
- `bnge_netdev.h` supplies `struct bnge_net`, `struct bnge_dev`, `struct bnge_db_info`, `struct bnge_tx_ring_info`, `struct bnge_rx_ring_info`, ring masks/sizes, and queue state fields.
- Linux core headers supply `READ_ONCE()`, `BITS_PER_LONG`, spinlocks, MMIO write helpers, endian conversion helpers, NAPI, SKB, netdev feature types, and IRQ return types.
- The macros assume descriptor page sizing constants such as `BNGE_PAGE_SHIFT`, `RX_DESC_CNT`, `TX_DESC_CNT`, and `CP_DESC_CNT` are already available through included local headers.

## Integration Points

- `bnge_txrx.c` is the direct implementation consumer for every function declaration and most helper macros in this header.
- Ring setup code must provide masks where `(index & mask)` is a valid wrap operation. These helpers assume ring sizes and masks are consistent.
- Doorbell setup must populate `struct bnge_db_info` with a valid `db_key64`, doorbell address, and ring index encoding state compatible with `DB_RING_IDX()`.
- Hardware/firmware completion format must use the same valid-bit toggling contract that `TX_CMP_VALID()`, `RX_CMP_VALID()`, `RX_AGG_CMP_VALID()`, and `NQ_CMP_VALID()` implement.
- Netdev operation tables and interrupt registration code elsewhere in the driver should reference the declared functions for TX, feature checks, NAPI, and MSI-X handling.

## Risks

- There are duplicate-looking macro names between this header and nearby local headers, especially ring macros and `BNGE_MIN_TX_DESC_CNT`. Divergence between duplicated definitions would be a maintenance hazard.
- TX opaque packing reserves 8 bits for ring index, 8 bits for BD count, and 16 bits for descriptor index. Larger future ring counts, descriptor counts, or masks would require a new encoding.
- The validity macros depend on `bn->cp_bit` and raw consumer counters being maintained exactly. A raw/ring counter mix-up can make valid completions appear invalid or stale completions appear fresh.
- `bnge_writeq_relaxed()` protects 32-bit split writes with `bd->db_lock`, but callers still need appropriate ordering barriers when descriptor visibility matters. The relaxed helper should not be substituted for ordered doorbell paths without checking barriers.
- Ring index macros use shifts based on `BNGE_PAGE_SHIFT - 4`, assuming 16-byte descriptors and page-based descriptor blocks. Descriptor size or page layout changes must revisit these formulas.
- `bnge_tx_avail()` computes used descriptors with unsigned subtraction and a ring mask. It is efficient, but it assumes producer/consumer wrap behavior matches `tx_ring_mask` exactly.

## Test/Build Signals

- Build should validate this header under both 32-bit and 64-bit configurations because `bnge_writeq_relaxed()` has architecture-dependent paths.
- Compile-time coverage should include consumers of all declared functions in `bnge_txrx.c` and netdev operation setup elsewhere in the driver.
- TX tests should exercise normal completions and coalesced completions to validate `SET_TX_OPAQUE()` and `TX_OPAQUE_PROD()` decoding.
- RX tests should exercise completion ring wraparound to validate the raw consumer toggle and `*_CMP_VALID()` macros.
- Ring-size configuration tests should confirm that RX, RX aggregate, TX, and completion masks match the assumptions in `RING_*()`, `*_RING()`, and `*_IDX()` helpers.
- Doorbell tests or runtime tracing should confirm that relaxed doorbell writes use valid DB keys and ring indexes, and that ordered paths still use an explicit barrier before notifying hardware.
