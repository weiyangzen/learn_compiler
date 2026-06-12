# Research: sources/linux/include/net/libeth/types.h

## Purpose
This header defines common libeth statistics and XDP queue helper types shared by libeth Rx/Tx code and drivers.

## Important APIs and Data Structures
`struct libeth_rq_napi_stats`, `struct libeth_sq_napi_stats`, and `struct libeth_xdpsq_napi_stats` provide hot-path counters with both named fields and flexible-array-style raw access. `struct libeth_xdpsq_lock` represents a potentially shared XDP send queue lock. `struct libeth_xdpsq_timer` binds a delayed cleanup work item to an XDP send queue and lock. `struct libeth_xdp_buff_stash` stores the minimal fields needed to pause and resume construction of an `xdp_buff`.

## Control Flow
Rx and Tx polling loops update the small stats structs locally and can aggregate by iterating their `raw` aliases. Shared XDPSQs use `libeth_xdpsq_lock` when multiple producers can access the queue. Lazy-cleaned XDPSQs use `libeth_xdpsq_timer` to schedule delayed cleanup when interrupts do not guarantee timely completion. Rx paths stash partial XDP buffer state and restore it in a later NAPI poll.

## Dependencies
The header depends on workqueues for delayed cleanup, spinlocks through included users, and XDP buffer/frame concepts. It is intentionally lightweight so Rx and Tx headers can include it.

## Integration Points
`libeth/tx.h` uses the SQ and XDPSQ stats in completion context. Rx drivers use RQ stats and `libeth_xdp_buff_stash` while handling fragmented or header-split frames. XDP queue management code embeds the lock and timer structures into driver queue objects.

## Risks
The `raw` flexible arrays rely on the named fields being contiguous and uniformly sized. The XDP stash stores only selected fields, so users must restore any additional `xdp_buff` state separately. Lazy cleanup timers must be canceled or drained during queue teardown to avoid use-after-free of queue/lock pointers.

## Test and Build Signals
Signals include stats aggregation over raw arrays, XDP TX queue sharing, delayed XDPSQ cleanup, Rx poll continuation after stashing an XDP buffer, queue teardown with pending delayed work, and compile checks for structure size/alignment in drivers.
