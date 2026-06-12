# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp.c

## Purpose
This file wires Wi-Fi 7 datapath operations into the common ath12k datapath abstraction and implements NAPI service dispatch across TX completion, RX, RX error, monitor, REO status, and refill rings.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_service_srng()` is the Wi-Fi 7 SRNG service routine.
- `ath12k_wifi7_dp_arch_ops` supplies architecture-specific callbacks for TX bank config, REO commands, RX TID management, link descriptor return, fragment cleanup, and RX queue assignment.
- `ath12k_wifi7_dp_device_alloc()` allocates and initializes `struct ath12k_dp`.
- `ath12k_wifi7_dp_device_free()` releases the datapath object.

## Control Flow
The SRNG service routine reads the interrupt group id, checks hardware ring masks, and processes each matching ring in priority order. It handles TX completions, REO RX errors, WBM RX releases, normal RX, RX monitor status, RX monitor destination, TX monitor destination, REO status, and host-to-RXDMA refill. Budget is reduced after each budgeted processing step and processing stops once the budget is exhausted.

Datapath allocation fills back pointers to `ab`, device, hardware params, HAL, and assigns the Wi-Fi 7 ops table. Free is a direct `kfree()`.

## Dependencies
The file depends on common datapath structures, Wi-Fi 7 RX/TX/monitor implementations, HAL SRNG identifiers, hardware ring masks, and common RX buffer replenish helpers.

## Integration Points
`core.c` installs the allocated `struct ath12k_dp` into `ab->dp`. Common interrupt/NAPI code calls `dp->ops->service_srng`. Peer and RX aggregation management call the function pointers in `ath12k_wifi7_dp_arch_ops`.

## Risks
Ring dispatch assumes ring masks and `num_rxdma_per_pdev` correctly map mac ids to SRNG ids. A single interrupt group can include multiple ring classes, so budget accounting must prevent starvation. The host-to-RXDMA refill call passes zero buffers requested, relying on common helper behavior. Several TODOs indicate unimplemented interrupt handlers and temporary exports.

## Test and Build Signals
Runtime signals include TX completions draining, normal RX delivery, RX error budget accounting, monitor mode traffic, REO command status handling, and refill rings staying populated. Build tests should confirm the ops table matches the common `ath12k_dp_arch_ops` layout.
