# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723bs_xmit.c

## Purpose
This file implements the RTL8723BS SDIO transmit pipeline. It aggregates queued `xmit_frame` objects into SDIO `xmit_buf` transfers, manages hardware TX FIFO free-page and OQT availability, writes buffers to SDIO TX ports, handles management/beacon special cases, and initializes/frees SDIO-specific transmit state.

## Important APIs and Data Structures
Public APIs are `rtl8723bs_xmit_buf_handler()`, `rtl8723bs_xmit_thread()`, `rtl8723bs_mgnt_xmit()`, `rtl8723bs_hal_xmit()`, `rtl8723bs_hal_xmitframe_enqueue()`, `rtl8723bs_init_xmit_priv()`, and `rtl8723bs_free_xmit_priv()`. Core helpers include `rtw_sdio_wait_enough_TxOQT_space()`, `rtl8723_dequeue_writeport()`, `xmit_xmitframes()`, and `rtl8723bs_xmit_handler()`. Important structures are `struct xmit_priv`, `struct xmit_frame`, `struct xmit_buf`, `struct hw_xmit`, `struct tx_servq`, `struct pkt_attrib`, and SDIO free-page fields in `struct hal_com_data`.

## Control Flow
Normal data frames enter `rtl8723bs_hal_xmit()`, set queue selection from priority, optionally issue ADDBA for busy non-control traffic, enqueue to xmit queues, and complete `SdioXmitStart`. The xmit thread waits on that completion, checks pending frames, and calls `xmit_xmitframes()`. Aggregation walks WMM hardware queues and per-station service queues under lock, allocates an `xmit_buf` as needed, coalesces frames, updates descriptors, counts stats, tracks page counts and aggregate count, and queues full buffers to the pending xmitbuf queue. `rtl8723bs_xmit_buf_handler()` waits on `xmit_comp`, dequeues pending buffers, checks hardware free pages and OQT space, writes the SDIO port, updates free-page accounting, and frees the buffer. Management transmit builds a descriptor immediately; beacon frames are written directly to the mapped pipe.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, the descriptor builder in `rtl8723b_hal_init.c`, SDIO buffer status helpers in `sdio_ops.c`, page/queue constants from `hal_com_reg.h`, queue mapping in `dvobj_priv`, Linux completions, spinlocks, and the generic xmit queue/coalesce/stat helpers.

## Integration Points
`sdio_ops.c` completes `xmit_comp` when free TX pages become available and implements `rtw_write_port()` through SDIO write-port ops. `sdio_halinit.c` initializes queue page budgets and SDIO max TX lengths used here. `rtl8723b_hal_init.c` supplies `rtl8723b_update_txdesc()`, which is called for first and aggregated frames.

## Risks
Aggregation state is delicate: `pxmitbuf->priv_data`, `k`, page counts, queue removal, and descriptor updates must stay consistent. This snapshot contains a duplicated `enqueue_pending_xmitbuf(pxmitpriv, pxmitbuf);` in one aggregation path, which is a strong review signal. Hardware resource waits can spin/yield under traffic pressure. Power/removal flags must be honored before port writes. Beacon direct-write failure must complete the submit context with an error.

## Test and Build Signals
Build signals include xmit queue helpers, SDIO free-page helpers, and descriptor constants resolving. Runtime signals include the xmit thread starting and terminating via completions, normal data aggregation into SDIO transfers, management and beacon transmit success, no TX FIFO page underflow, OQT counters decreasing and refreshing, and correct freeing of pending xmit buffers on teardown.
