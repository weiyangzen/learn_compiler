# Research: sources/linux/drivers/scsi/elx/efct/efct_hw_queues.c

## Purpose

`efct_hw_queues.c` owns construction, destruction, and receive-buffer recycling for EFCT hardware queues. It builds EQ/CQ/MQ/WQ/RQ objects on top of SLI queues, maps WQs to interrupt-affine CPUs, processes RQ-pair completions into unsolicited sequences, and reposts RQ buffers after upper layers finish with them.

## Important APIs/Data Structures

- `efct_hw_init_queues()`: creates one EQ per configured vector, one MQ, one WQ per EQ, a CQ set for RQs, and an RQ-pair set.
- `efct_hw_map_wq_cpu()`: creates `hw->wq_cpu_array` from PCI IRQ affinity masks.
- `efct_hw_new_eq()`, `efct_hw_new_cq()`, `efct_hw_new_cq_set()`, `efct_hw_new_mq()`, `efct_hw_new_wq()`, `efct_hw_new_rq_set()`: queue allocation wrappers.
- `efct_hw_del_eq()`, `efct_hw_del_cq()`, `efct_hw_del_mq()`, `efct_hw_del_wq()`, `efct_hw_del_rq()`, `efct_hw_queue_teardown()`: queue object cleanup.
- `efct_hw_rqpair_process_rq()`: decodes RQ CQEs, locates consumed buffers, fills `struct efc_hw_sequence`, and calls `efct_unsolicited_cb()`.
- `efct_hw_rqpair_sequence_free()` and `efct_efc_hw_sequence_free()`: repost header/payload buffer pairs.
- `rq_tracker` per `struct hw_rq`: maps queue indexes back to sequence objects.

## Control Flow

Queue initialization starts with zeroed counts and an empty `eq_list`. For each configured EQ, the file creates an EQ, creates one mailbox CQ/MQ on the first EQ, and creates a WQ CQ plus WQ. After per-vector queues exist, it creates an RQ CQ set and an RQ pair set, marks each RQ as MRQ, and records the base MRQ ID.

At receive time, `efct_hw_rqpair_process_rq()` parses the CQE for RQ ID and buffer index. Error statuses either recycle consumed buffers or log insufficient-buffer conditions. On success, it maps RQ ID through the queue hash, pulls the sequence from `rq_tracker`, updates header and payload DMA lengths, records FCFI and originating EQ in `seq->hw_priv`, and dispatches the sequence to `efct_unsolicited_cb()`.

Recycling reverses that flow. `efct_hw_rqpair_sequence_free()` calls `efct_hw_rqpair_put()`, which writes the payload buffer then the header buffer, verifies both queue indexes match, and stores the sequence pointer back into `rq_tracker`. In RQ-pair mode, ringing the header queue posts both buffers.

## Dependencies

This file depends on SLI queue allocation and parsing helpers: `sli_queue_alloc()`, `sli_cq_alloc_set()`, `sli_fc_rq_set_alloc()`, `sli_fc_rqe_rqid_and_index()`, `sli_fc_rqe_length()`, `sli_fc_rqe_fcfi()`, and `sli_rq_write()`. It uses PCI IRQ affinity through `pci_irq_get_affinity()`, CPU masks, spinlocks embedded in SLI queues, Linux lists, and `efct_unsolicited_cb()` from the unsolicited-frame path.

## Integration Points

- `efct_hw_init()` calls `efct_hw_init_queues()` and `efct_hw_map_wq_cpu()`.
- `efct_hw_cq_process()` calls `efct_hw_rqpair_process_rq()` for RQ completions.
- `efct_hw_rx_post()` and upper layers call `efct_hw_rqpair_sequence_free()` to keep receive rings populated.
- `efct_unsol.c` receives sequences from this file and eventually returns them for reposting.

## Risks

- Queue construction uses fixed-size arrays and assumes `config.n_eq` fits EFCT limits.
- RQ-pair correctness depends on matching header and payload queue indexes; mismatches trigger warnings and can desynchronize receive buffers.
- `rq_tracker` is the only mapping from consumed RQ index to sequence; missing or stale entries drop frames and may leak buffers.
- `efct_hw_map_wq_cpu()` can leave CPUs unmapped if PCI affinity masks are unavailable; HW IO allocation falls back to WQ 0 later.
- Error paths during set allocation must free partially allocated queue wrappers and trackers.

## Test/Build Signals

Build should cover queue APIs together with `efct_hw.c` prototypes. Runtime signals include logs for EQ/CQ/MQ/WQ/RQ creation, no RQ tracker NULL errors, successful unsolicited FCP command dispatch, stable receive ring depth under load, and clean queue teardown without list corruption.
