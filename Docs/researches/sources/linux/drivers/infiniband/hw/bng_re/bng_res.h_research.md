# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_res.h

## Purpose

This header defines resource-layer constants, PBL/HWQ data structures, doorbell helpers, queue indexing helpers, stats structures, chip/resource contexts, and public allocation APIs for the `bng_re` driver.

## Important APIs/Data Structures

- Timeout and PBL constants define firmware timeout defaults and maximum pages per PBL level.
- Pointer macros `PTR_PG()` and `PTR_IDX()` index PBL pointer pages.
- `HWQ_CMP()` and `HWQ_FREE_SLOTS()` implement ring index wrapping and free-slot computation.
- Doorbell constants and epoch/toggle enums define DB record encoding.
- `struct bng_re_reg_desc` describes mapped BAR/register regions.
- `struct bng_re_db_info` stores doorbell pointer, associated HWQ, XID/ring ID, slot/toggle/epoch state, and flags.
- `struct bng_re_chip_ctx` stores chip and HWRM/stats attributes.
- `struct bng_re_pbl`, `enum bng_re_pbl_lvl`, `enum bng_re_hwq_type`, `struct bng_re_sg_info`, `struct bng_re_hwq_attr`, and `struct bng_re_hwq` describe queue memory and PBL layouts.
- `struct bng_re_stats` stores coherent stats DMA memory and firmware stats context ID.
- `struct bng_re_res` carries PCI, chip context, and device attributes for allocation helpers.
- Inline helpers `bng_re_get_qe()`, `bng_re_ring_db()`, `bng_re_ring_nq_db()`, and `bng_re_hwq_incr_cons()` are used in hot queue paths.

## Control Flow

Queue users call `bng_re_get_qe()` to map an element index to a page and offset using `qe_ppg` and `element_size`. Doorbell users call `bng_re_ring_db()` or `bng_re_ring_nq_db()` after updating queue consumer state; these helpers encode the XID, type, index, epoch, valid bit, and optional CQ toggle, then issue a 64-bit MMIO write. Consumers advance with `bng_re_hwq_incr_cons()`, which wraps at `max_elements` and toggles the consumer epoch bit.

## Dependencies

The header depends on firmware HSI definitions from `bng_roce_hsi.h` for doorbell and capability constants. It also assumes kernel DMA, PCI, MMIO, spinlock, and page-size types are available through including contexts.

## Integration Points

`bng_res.c` implements the declared allocation/free functions. `bng_fw.c` uses HWQ, DB, and queue helpers for CMDQ/CREQ operation. `bng_dev.c` stores a `struct bng_re_res` inside the top-level device and passes it to firmware/resource layers. Other local driver layers use `struct bng_re_stats` for firmware stats context setup.

## Risks

Doorbell encoding must match hardware exactly; incorrect epoch, toggle, XID, or index bits can stall queues or mis-arm interrupts. `HWQ_FREE_SLOTS()` assumes power-of-two queue sizes initialized by `bng_re_alloc_init_hwq()`. `bng_re_get_qe()` assumes valid `pbl_ptr`, `qe_ppg`, and element size. The `_is_max_srq_ext_supported()` helper exposes firmware capability interpretation and must track HSI bit definitions.

## Test/Build Signals

Build coverage checks consistency with HSI constants and implementation users. Runtime signals include correct queue wraparound, valid CREQ polling, successful CMDQ submissions, and interrupt rearming via doorbells. Failures would appear as command timeouts, missing CREQ completions, or queue memory faults.
