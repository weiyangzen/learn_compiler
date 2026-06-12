# Research: sources/linux/drivers/net/wireless/ath/ath9k/link.c

## Purpose

`link.c` implements link health monitoring, hardware hang detection, periodic calibration, ANI management, PAPRD training, PLL hang workarounds, and survey statistics updates. It is the maintenance loop that keeps an already initialized ath9k device calibrated and resets it when MAC, TX, RX, PLL, or calibration state appears stuck.

## Important APIs and Data Structures

- `ath_hw_check_work()` is the delayed work item for periodic MAC/TX/RX health checks.
- `ath_hw_check()` checks baseband/MAC liveness and queues `RESET_TYPE_MAC_HANG` on failure.
- `ath_hw_pll_work()` checks the PLL workaround path for affected chips and queues `RESET_TYPE_PLL_HANG`.
- `ath_paprd_calibrate()` sends PAPRD training frames, creates PAPRD curves, and activates tables.
- `ath_ani_calibrate()` is the timer callback for ANI, long/short calibration, survey updates, and PAPRD scheduling.
- `ath_start_ani()`, `ath_stop_ani()`, and `ath_check_ani()` manage ANI state from interface/beacon association state.
- `ath_update_survey_stats()` and `ath_update_survey_nf()` maintain per-channel `struct survey_info`.

## Control Flow

The delayed health check invokes `ath_hw_check()`, `ath_tx_complete_check()`, and `ath_hw_rx_inactive_check()`. If all checks pass, it requeues itself using `ATH_HW_CHECK_POLL_INT`; if one fails, that helper queues a reset and the work item stops.

`ath_tx_complete_check()` scans AC TX queues. If a queue remains non-empty after already being marked `axq_tx_inprogress`, it treats TX as hung and queues `RESET_TYPE_TX_HANG`. `ath_hw_rx_inactive_check()` compares elapsed time and `rx_active_count`; low interrupt activity over the interval queues `RESET_TYPE_RX_INACTIVE`.

ANI calibration runs from `common->ani.timer`. It skips calibration while hardware is asleep until a skip threshold sets `PS_WAIT_FOR_ANI`; when awake it computes whether long calibration, short calibration, and ANI monitoring are due. Failed hardware calibration queues `RESET_TYPE_CALIBRATION`. The next timer interval is the minimum needed for long calibration, ANI polling, and short calibration if calibration is incomplete.

PAPRD calibration is queued after ANI when supported and not complete. It constructs a nullfunc training skb, sends it per TX chain through normal TX, waits for completion, asks AR9003 helpers to create curves, and activates the PAPRD tables when a chain succeeds.

## Dependencies

This file depends on `ath9k.h`, mac80211 work/timer APIs, jiffies timing, ath9k reset queueing, power-save wake/restore, TX queue locking, hardware liveness/calibration/ANI/PAPRD helpers, survey cycle counters, and beacon/opmode state stored in `struct ath_softc`, `struct ath_hw`, and `struct ath_common`.

## Integration Points

- `init.c` wires `hw_check_work`, `hw_pll_work`, `paprd_work`, and the ANI timer.
- `main.c` starts/stops health work around reset, flush, start, and stop paths.
- `recv.c` increments `rx_active_count`, which `ath_hw_rx_inactive_check()` consumes.
- mac80211 survey callbacks in `main.c` call `ath_update_survey_stats()`.
- Reset causes generated here are consumed by `ath9k_queue_reset()` and `ath_reset_work()`.

## Risks

- Health checks are heuristic; overly aggressive thresholds can reset working hardware, while weak thresholds can leave hangs unresolved.
- `ath_hw_pll_rx_hang_check()` uses a static counter shared at function scope, which assumes acceptable global behavior across devices.
- PAPRD sends a reused skb through TX training logic; ownership and completion timing must remain correct.
- ANI must respect power-save state, or calibration can run while hardware is asleep.
- Survey statistics rely on cycle counter locking and clock-rate scaling; bad updates can misreport channel utilization.

## Test and Build Signals

Build signals include successful compilation with AR9003 PAPRD helpers, ANI, survey, and reset paths enabled. Runtime signals include periodic health work requeueing, reset counters for TX/RX/MAC/PLL/calibration events, stable ANI timer behavior, survey data returned by mac80211, and absence of PAPRD timeout or calibration failure spam during association and beaconing.
