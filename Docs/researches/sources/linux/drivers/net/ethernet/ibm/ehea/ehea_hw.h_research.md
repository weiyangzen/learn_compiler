# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_hw.h

## Purpose

This header describes the eHEA hardware register-page layouts and provides inline MMIO helpers used to notify firmware-backed queues and completion queues. It is the low-level register access layer beneath the queue and netdev code.

## Important APIs/Data Structures

- `struct ehea_qptemm`, `struct ehea_mrmwmm`, `struct ehea_qpedmm`, `struct ehea_cqtemm`, and `struct ehea_eqtemm` model QP, memory-region/window, QP extended, CQ, and EQ mapped register pages.
- `QPTEMM_OFFSET`, `MRMWMM_OFFSET`, `QPEDMM_OFFSET`, `CQTEMM_OFFSET`, and `EQTEMM_OFFSET` compute register offsets with `offsetof`.
- `epa_load`, `epa_store`, and `epa_store_acc` perform raw 64-bit MMIO loads/stores through `struct h_epa`.
- Queue doorbell helpers include `ehea_update_sqa`, `ehea_update_rq1a`, `ehea_update_rq2a`, `ehea_update_rq3a`, `ehea_update_feca`, `ehea_reset_cq_n1`, and `ehea_reset_cq_ep`.

## Control Flow

Transmit and receive code writes work queue entries in normal memory, synchronizes as needed, then calls the update helpers here to inform hardware about newly available SQ/RQ entries. NAPI completion handling calls CQ helpers to acknowledge consumed completion entries and re-enable event generation. MMIO writes either read back for explicit synchronization (`epa_store`) or use the access-only store path (`epa_store_acc`) where the caller already handles ordering.

## Dependencies

This header depends on `struct h_epa`, `struct ehea_qp`, and `struct ehea_cq` from `ehea.h`, and on `EHEA_BMASK_*` bitfield helpers. It also depends on architecture MMIO primitives such as `__raw_readq` and `__raw_writeq` being available through included PowerPC/Linux headers.

## Integration Points

`ehea_qmr.h` uses the posting helpers when inline queue operations notify hardware. `ehea_main.c` uses CQ acknowledgement helpers in NAPI polling. `ehea_phyp.h` creates and destroys the `h_epas` mappings that make these MMIO accesses valid.

## Risks

Register layout structs are offset contracts with firmware; inserting fields or changing padding would break MMIO offsets. The update helpers rely on correct IBM bitfield masks, and the RQ helper names use specific queue registers, so copy/paste changes can misdirect doorbells. MMIO ordering is subtle: callers must pair memory writes, barriers, and `epa_store_acc` correctly.

## Test/Build Signals

Build signals are successful inline compilation wherever queue helpers are used. Runtime signals include posted TX/RX work being consumed after `ehea_update_*`, CQ interrupts/events being re-armed by `ehea_reset_cq_*`, and no queue stalls that would indicate missing or misordered doorbell writes.
