# Research: sources/linux/drivers/net/wireless/ath/ath5k/qcu.c

## Purpose

`qcu.c` configures ath5k transmit queues through the Queue Control Unit (QCU) and Distributed Coordination Function Control Unit (DCU). It maps logical queue types to hardware queues, stores per-queue configuration in `ah->ah_txq[]`, validates contention-window and AIFS values, programs per-queue retry/IFS/burst/CBR/beacon behavior, updates per-queue interrupt masks, and sets global inter-frame-space timings.

The file also handles the AR5210 special case. AR5210 has only two transmit queues and no QCU/DCU block, so queue setup and retry/IFS programming take different register paths.

## Important APIs/Data Structures

Main entry points:

- `ath5k_hw_num_tx_pending()`: returns pending frame count for an active queue, with special handling when `TXE` remains set but the pending count is zero.
- `ath5k_hw_release_tx_queue()`: marks a queue inactive and clears its status bit from the queue-status mask.
- `ath5k_hw_get_tx_queueprops()`: copies stored `struct ath5k_txq_info` for a queue.
- `ath5k_hw_set_tx_queueprops()`: validates and stores queue type, subtype, flags, AIFS, contention windows, CBR, burst, and ready-time properties.
- `ath5k_hw_setup_tx_queue()`: maps requested queue type to a hardware queue ID, initializes `ah_txq[queue]`, applies supplied properties, and marks the queue active in `ah_txq_status`.
- `ath5k_hw_set_tx_retry_limits()`: writes retry limits to AR5210 no-DCU or AR5211+ DCU registers.
- `ath5k_hw_reset_tx_queue()`: programs one AR5211+ QCU/DCU queue from `ah_txq[queue]`.
- `ath5k_hw_set_ifs_intervals()`: computes and writes global SIFS/EIFS/slot timing.
- `ath5k_hw_init_queues()`: initializes all configured queues after reset and ensures IFS timing is set.

Important state:

- `struct ath5k_txq_info` stores per-queue type, subtype, flags, contention windows, AIFS, CBR interval/overflow, burst time, and ready time.
- `ah->ah_txq[]` is the authoritative in-memory queue configuration.
- `ah->ah_txq_status` tracks active queues and filters interrupt masks.
- `ah->ah_txq_imr_txok`, `txerr`, `txurn`, `txdesc`, `txeol`, `cbrorn`, `cbrurn`, `qtrig`, and `nofrm` mirror per-queue secondary interrupt mask state.
- `ah->ah_retry_short` and `ah->ah_retry_long` feed retry-limit registers.
- `ah->ah_current_channel`, `ah->ah_bwmode`, `ah->sbands[]`, and supported rate flags drive IFS/EIFS calculation.

The local helper `ath5k_cw_validate()` clamps contention windows to 1023 and normalizes them to a power-of-two-minus-one form, matching hardware expectations.

## Control Flow

Queue setup starts with `ath5k_hw_setup_tx_queue()`. On two-queue AR5210 hardware, data maps to the data queue and beacon/CAB maps to the beacon queue. On later hardware, data queues use the WME subtype as the queue ID, UAPSD uses the UAPSD queue ID, and beacon/CAB use fixed queue IDs. The selected `ah_txq` slot is cleared, its type is set, optional properties are validated by `ath5k_hw_set_tx_queueprops()`, and the queue is marked active in `ah_txq_status`.

`ath5k_hw_set_tx_queueprops()` rejects inactive queues, copies requested values, clamps AIFS to `0xFC` to avoid DCU hangs, normalizes CW min/max, and automatically enables post-frame-backoff disable for voice/video data queues and UAPSD. This keeps caller-supplied WME values inside the hardware-safe range before register programming.

`ath5k_hw_init_queues()` resets each queue on AR5211+ by calling `ath5k_hw_reset_tx_queue()`. AR5210 skips QCU/DCU queue reset and only writes no-DCU retry limits. After queue setup it enables turbo IFS behavior for 40 MHz mode and sets default IFS intervals when no coverage class has already overridden them.

`ath5k_hw_reset_tx_queue()` skips inactive queues and AR5210. For active AR5211+ queues it writes local DCU IFS settings, retry limits, misc DCU behavior, optional CBR scheduling, ready-time, burst duration, backoff policy flags, type-specific beacon/CAB/UAPSD behavior, queue-specific interrupt mask bits, secondary interrupt mask registers, TXNOFRM state, and finally maps each DCU to its matching QCU for the driver's 1:1 queue model.

`ath5k_hw_set_ifs_intervals()` validates the slot time, computes SIFS in clock units, chooses the lowest supported rate in the current band/bandwidth, computes ACK transmit duration and EIFS, then writes either AR5210 IFS registers or AR5211+ DCU global IFS registers. It handles half/quarter-rate support by selecting rates with `IEEE80211_RATE_SUPPORTS_10MHZ` or `IEEE80211_RATE_SUPPORTS_5MHZ` as needed.

## Dependencies

The file includes `ath5k.h`, `reg.h`, `debug.h`, and `<linux/log2.h>`. `reg.h` supplies the QCU/DCU/no-DCU register addresses and masks used throughout, including `AR5K_QUEUE_STATUS`, `AR5K_QCU_TXE`, `AR5K_DCU_*`, `AR5K_QCU_*`, `AR5K_SIMR*`, `AR5K_TXNOFRM`, `AR5K_IFS*`, and `AR5K_SLOT_TIME`.

It relies on register helpers and queue bit helpers such as `ath5k_hw_reg_read()`, `ath5k_hw_reg_write()`, `AR5K_REG_SM`, `AR5K_REG_WRITE_BITS`, `AR5K_REG_ENABLE_BITS`, `AR5K_REG_DISABLE_BITS`, `AR5K_REG_READ_Q`, `AR5K_REG_WRITE_Q`, `AR5K_Q_ENABLE_BITS`, and `AR5K_Q_DISABLE_BITS`.

IFS calculation depends on channel/rate metadata in mac80211-like structures (`struct ieee80211_channel`, `struct ieee80211_supported_band`, and `struct ieee80211_rate`) and helper functions that convert between hardware clocks and microseconds or calculate frame duration.

## Integration Points

Queue setup is consumed by the transmit path and reset path. Callers configure queues with `ath5k_hw_setup_tx_queue()` and `ath5k_hw_set_tx_queueprops()`, then reset/init invokes `ath5k_hw_init_queues()` to push the stored configuration into hardware.

The file integrates with interrupt setup by maintaining per-queue IMR mirror fields and writing the SIMR registers. It also integrates with beacon/CAB operation through queue-type-specific DBA-gated scheduling, ready-time programming, and arbiter lockout settings.

Global timing integrates with PHY/channel state: current band, bandwidth mode, supported rates, and coverage class decide slot/SIFS/EIFS values. The IFS setup must match channel mode and PHY clock assumptions established by PHY initialization.

## Risks

DCU AIFS values above `0xFC` can hang hardware; the setter clamps this but direct manipulation of `ah_txq` would bypass the guard. Contention windows must stay compatible with power-of-two-minus-one hardware assumptions.

Queue ID mapping is chip-generation-sensitive. AR5210 has no QCU/DCU and only two queues, while later chips use up to ten practical QCU/DCU queues out of twelve theoretical TX queues. Mis-mapping queue types can break beacon/CAB or WME traffic.

Interrupt masks are built incrementally and filtered against `ah_txq_status`. Bugs in status bookkeeping can leave stale queue interrupts enabled or suppress needed interrupts. `ath5k_hw_release_tx_queue()` only marks inactive and clears status; it does not itself rewrite all hardware SIMR registers.

IFS timing depends on the lowest usable rate for the current bandwidth. Missing or mismatched supported-band rate flags cause `WARN_ON(!rate)` and `-EINVAL`. Wrong timing can create poor medium access behavior or interoperability problems even when transmit queues appear functional.

The CAB ready-time expression subtracts software and DMA beacon response constants before scaling; invalid or too-small ready times could underflow because the expression is computed in unsigned register data.

## Test/Build Signals

Build signals include successful compilation of ath5k queue code with `reg.h`, especially around QCU/DCU register macros and queue flag enums.

Runtime signals include successful creation of data, UAPSD, beacon, and CAB queues; `ath5k_hw_num_tx_pending()` returning sensible values; no queue reset errors from `ath5k_hw_init_queues()`; correct per-queue TXOK/TXERR/TXDESC/TXEOL/TXURN interrupt delivery; and stable beacon/CAB transmission after reset.

Timing validation should cover default 20 MHz, 40 MHz turbo, 10 MHz, and 5 MHz modes, plus both AR5210 and AR5211+ code paths. Tests should exercise invalid slot times, inactive queues, WME voice/video post-frame-backoff behavior, and queue release followed by reinitialization.
