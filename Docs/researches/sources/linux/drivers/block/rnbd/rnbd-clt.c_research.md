# Research: sources/linux/drivers/block/rnbd/rnbd-clt.c

## Purpose
This is the RNBD client implementation. It establishes or reuses RTRS sessions, negotiates RNBD protocol parameters, maps remote exports into Linux block devices, submits block requests over RDMA, handles reconnect/remap logic, and tears everything down on unmap or module exit.

## Important APIs/Data Structures
- Global state includes `sess_list`, `sess_lock`, `index_ida`, and `rnbd_clt_wq`, which together track all sessions, device IDs, and parallel unmap work on unload.
- `rnbd_get_iu`/`rnbd_put_iu` allocate and release `struct rnbd_iu`, pairing RNBD user messages and I/O with RTRS permits and scatter-gather storage.
- `send_msg_sess_info`, `send_msg_open`, and `send_msg_close` implement the control protocol on the RTRS admin connection.
- `rnbd_queue_rq`, `rnbd_client_xfer_request`, `rnbd_rdma_poll`, and `rnbd_softirq_done_fn` are the blk-mq data path and completion path.
- Session/queue helpers such as `rnbd_get_permit`, `rnbd_put_permit`, `rnbd_rerun_if_needed`, and `rnbd_clt_dev_add_to_requeue` implement fairness and recovery when permits are exhausted.
- Public lifecycle entry points are `rnbd_clt_map_device`, `rnbd_clt_unmap_device`, `rnbd_clt_remap_device`, and `rnbd_clt_resize_disk`.

## Control Flow
Module init registers the block major, creates sysfs control files, and allocates a workqueue. A map request checks for duplicate device paths, finds or creates a session, negotiates session info, sends `RNBD_MSG_OPEN`, builds queue limits from the server response, allocates a blk-mq disk, and adds it to the system. Normal I/O flows through `rnbd_queue_rq`: it acquires an RTRS I/O permit, builds an SG table, serializes the request into RNBD format, and lets completion end the request. Link events mark devices disconnected or asynchronously remap them after reconnect. Unmap tears down sysfs, gendisk state, list membership, and optionally sends `RNBD_MSG_CLOSE`. Module exit first blocks new sysfs access, closes RTRS sessions, queues parallel forced unmaps, and then destroys global state.

## Dependencies
Relies on the Linux block layer, blk-mq, scatter-gather APIs, IDA allocation, workqueues, gendisk helpers, and the RTRS client library. It also depends on the protocol definitions and sysfs helpers in the adjacent RNBD files.

## Integration Points
`rnbd-clt-sysfs.c` is the control-plane front end to this file. The block layer calls its blk-mq ops. The RTRS client calls `rnbd_clt_link_ev` for disconnect/reconnect events. Server compatibility is defined entirely by `rnbd-proto.h`.

## Risks
This file is dominated by concurrency and lifetime management risks: devices and sessions carry independent refcounts, async open/close confirmations can race teardown, and queue restart logic relies on subtle busy-counter and bitmap ordering. Reconnect handling is also careful to avoid blocking from RTRS link-event context. Small mistakes here would manifest as hangs, leaked permits, double-free of kobjects, or remap failures after transient link loss.

## Test/Build Signals
Module init contains `BUILD_BUG_ON` checks for all control-message structure sizes, which is a strong ABI guard. Beyond that, validation is integration-heavy: successful map/unmap, reconnect/remap behavior, blk-mq request completion, and absence of kernel warnings under teardown stress.
