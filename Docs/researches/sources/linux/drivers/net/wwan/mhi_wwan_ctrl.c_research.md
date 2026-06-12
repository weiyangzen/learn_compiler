# Research: sources/linux/drivers/net/wwan/mhi_wwan_ctrl.c

## Purpose
Implements a generic WWAN control-port driver over MHI channels. It exposes MHI control channels such as DUN, MBIM, QMI, DIAG, FIREHOSE, and NMEA as WWAN ports and moves SKBs between WWAN core and MHI queues.

## Important APIs/Data Structures
Module entry is `module_mhi_driver(mhi_wwan_ctrl_driver)`. `struct mhi_wwan_dev` stores the MHI device, WWAN port, capability flags, MTU, TX/RX locks, RX refill work, and RX descriptor budget. WWAN port ops are `mhi_wwan_ctrl_start`, `mhi_wwan_ctrl_stop`, and `mhi_wwan_ctrl_tx`. MHI callbacks are `mhi_ul_xfer_cb` and `mhi_dl_xfer_cb`.

## Control Flow
Probe allocates state, records UL/DL capabilities, and creates a WWAN port of the type carried in the MHI ID table. Start prepares MHI transfer channels, initializes RX budget from free DL descriptors, and fills the RX queue. RX refill allocates SKBs up to the descriptor budget and uses an SKB destructor to replenish budget only after WWAN core consumes each buffer. TX checks MTU and UL capability, queues to MHI, and turns WWAN TX off when the MHI queue is full. UL completion consumes the SKB and turns TX back on when space exists. DL completion sets SKB length and forwards it to `wwan_port_rx`.

## Dependencies
Depends on Linux MHI bus APIs, WWAN port APIs, SKBs, workqueues, spinlocks, and MHI channel descriptors.

## Integration Points
Binds to named MHI channels and registers WWAN control ports under the MHI controller device. It is the control-plane counterpart to data-plane MHI MBIM networking.

## Risks
RX lifetime budgeting depends on the WWAN core releasing SKBs and invoking the destructor; stuck user-space consumers can hold budget. Stop clears refill state and cancels work before unpreparing MHI, but callbacks during channel teardown must tolerate error statuses. TX uses `mhi_queue_is_full` after queueing, so failure paths should be checked for SKB ownership expectations.

## Test/Build Signals
Requires MHI and WWAN core. Tests should cover every ID-table channel type, DL-only/UL-only capability cases, MTU rejection, queue-full TX flow control, RX refill under consumer backpressure, and transfer teardown with callback statuses including `-EOVERFLOW`.
