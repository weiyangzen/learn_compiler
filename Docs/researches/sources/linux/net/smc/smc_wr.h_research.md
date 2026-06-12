# Research: sources/linux/net/smc/smc_wr.h

## Purpose

`smc_wr.h` declares the SMC-R work-request API and small inline helpers used by CDC, LLC, and TX data paths to post and track RDMA sends and receives.

## Important APIs and Data Structures

- `SMC_WR_TX_WAIT_FREE_SLOT_TIME`, `SMC_WR_TX_SIZE`, and `SMC_WR_TX_PEND_PRIV_SIZE` define send slot timing and buffer/private storage sizes.
- `struct smc_wr_tx_pend_priv` is opaque completion-handler context storage embedded in pending sends.
- `smc_wr_tx_handler`, `smc_wr_tx_filter`, and `smc_wr_tx_dismisser` describe callback shapes for send completion users.
- `struct smc_wr_rx_handler` maps a WR message type to an RX handler.
- Inline helpers manage WR IDs, link references, CQ drain waits, TX/register wait wakeups, and posting receive WRs.

## Control Flow

`smc_wr_tx_get_next_wr_id()` atomically increments a link's send WR ID. `smc_wr_tx_link_hold()` checks whether the link is sendable and takes a percpu reference; `smc_wr_tx_link_put()` releases it. `smc_wr_rx_post()` increments the receive WR ID in tasklet context, maps it to a receive slot with modulo arithmetic, writes the WR ID, and posts the receive WR to the QP.

## Dependencies

The header depends on atomic operations, RDMA verbs, division helpers, SMC core structures, and link state helpers such as `smc_link_sendable()`.

## Integration Points

SMC CDC/LLC code uses TX slot APIs and RX handler registration. TX data code uses WR IDs and RDMA write templates. Link setup, teardown, and IB device lifecycle call the allocation and CQ handler declarations.

## Risks

The receive post helper assumes tasklet serialization for `wr_rx_id`, so using it from arbitrary concurrent contexts would race. Link reference helpers must bracket operations that dereference sendable links across teardown. The private pending storage has a fixed size and users must not overrun it.

## Test and Build Signals

Build signals include type compatibility with all WR users. Runtime tests should show monotonically unique WR IDs, receive queue refill after completions, no sends after link teardown begins, and clean waits in drain/register/send paths.
