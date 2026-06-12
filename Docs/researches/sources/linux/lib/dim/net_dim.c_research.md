# Research: sources/linux/lib/dim/net_dim.c

## Purpose
This file implements Dynamic Interrupt Moderation policy for network devices. It manages RX/TX moderation profiles, per-device IRQ moderation state, and the network-specific DIM tuning loop.

## Important APIs/Data Structures
Exported APIs include `net_dim_get_rx_moderation()`, `net_dim_get_def_rx_moderation()`, `net_dim_get_tx_moderation()`, `net_dim_get_def_tx_moderation()`, `net_dim_init_irq_moder()`, `net_dim_free_irq_moder()`, `net_dim_setting()`, `net_dim_work_cancel()`, `net_dim_get_rx_irq_moder()`, `net_dim_get_tx_irq_moder()`, `net_dim_set_rx_mode()`, `net_dim_set_tx_mode()`, and `net_dim()`. Data includes RX/TX EQE/CQE profile tables, `struct dim_irq_moder`, `struct dim`, `struct dim_cq_moder`, and RCU-protected profile pointers.

## Control Flow
Profile getter functions copy a table entry and annotate its period mode. Initialization allocates `dev->irq_moder`, stores flags and work callbacks, duplicates RX/TX profile arrays according to enabled directions, and publishes them with RCU. The main `net_dim()` state machine waits for enough events, calculates stats, runs `net_dim_decision()`, schedules work when the profile index changes, and starts new measurement windows otherwise. The decision logic compares bandwidth first, then packets, then event rate, turns direction on non-improvement, parks on top or when tired, and steps profile indexes within bounds.

## Dependencies
The file depends on `<linux/dim.h>`, network device structures, workqueues, RCU, allocation helpers, and RTNL locking for teardown.

## Integration Points
Network drivers initialize moderation profiles on their `net_device`, call `net_dim_setting()` for each DIM instance, feed samples into `net_dim()`, and use the scheduled work callback to apply the new moderation returned by `net_dim_get_*_irq_moder()`.

## Risks
Profile pointers are RCU-managed and must be accessed under the right lock/read-side section. Mode setters use `WRITE_ONCE()` and affect subsequent DIM setup. Bad driver callbacks or missing work cancellation can leave scheduled work after teardown. Tuning thresholds can oscillate under noisy traffic if stats windows are too small.

## Test/Build Signals
Signals include builds with `CONFIG_DIMLIB`, driver tests for RX/TX profile initialization and teardown, RCU correctness checks, sample sequences that improve/worsen/saturate, and work scheduling when profile indexes change.
