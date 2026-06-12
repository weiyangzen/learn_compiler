# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9002_mac.c

## Purpose

This file supplies AR9002 MAC operations for ath9k. It enables receive DMA, links descriptors, decodes interrupts, fills transmit descriptors, parses transmit completion status, sets up receive descriptors, and attaches those callbacks to the generic ath9k hardware operation table.

## Important APIs/Data Structures

- `ar9002_hw_attach_mac_ops()` is the integration entry point. It installs AR9002-specific callbacks into `struct ath_hw_ops`.
- `ar9002_hw_get_isr()` reads MAC and synchronous interrupt status registers and maps hardware bits to `enum ath9k_int` flags.
- `ar9002_set_txdesc()` converts `struct ath_tx_info` into an AR5416-format transmit descriptor.
- `ar9002_hw_proc_txdesc()` converts descriptor completion fields into `struct ath_tx_status`.
- `ath9k_hw_setuprxdesc()` initializes receive descriptor size and interrupt-request flags and is exported with `EXPORT_SYMBOL`.
- `ar9002_hw_get_duration()` extracts retry-duration fields for rate-series indexes 0 through 3.
- Descriptor handling uses `struct ath_desc`, `struct ar5416_desc`, `AR5416DESC()`, `READ_ONCE()`, and `WRITE_ONCE()` to coordinate with hardware-visible memory.

## Control Flow

- RX enabling is direct: `ar9002_hw_rx_enable()` writes `AR_CR_RXE(ah)` to `AR_CR`.
- Interrupt handling first decides whether an interrupt is pending. Non-AR9100 hardware checks async cause and RTC state before reading `AR_ISR`, then separately reads synchronous causes. AR9100 reads `AR_ISR` directly.
- `ar9002_hw_get_isr()` expands beacon miscellaneous interrupts from `AR_ISR_S2`, optionally uses RAC registers when `ATH9K_HW_CAP_RAC_SUPPORTED` is present, maps RX/TX/generic timer conditions to ath9k software bits, updates `ah->intr_txqs`, handles sync fatal conditions, clears non-RAC status registers, and returns whether work was found.
- Transmit descriptor setup clears previous status fields, writes link/data pointers, programs buffer length and encryption type, conditionally sets rate tries/rates for first or last aggregate positions, handles aggregate first/middle/last flags, and programs RTS/CTS durations, chain selection, rate flags, and per-series TX power.
- Transmit completion processing waits for `AR_TxDone` in `ds_txstatus9`, then reads status registers to populate timestamp, ACK/error status, retry counters, BA bitmap, RSSI/EVM fields, final rate index, sequence number, and underrun recovery via `ath9k_hw_updatetxtriglevel()`.
- RX descriptor setup masks size with `AR_BufLen`, applies `AR_RxIntrReq` when requested, and clears the RX union status area.

## Dependencies

- Includes `hw.h` for ath9k core structures, descriptor definitions, register macros, capability flags, revision predicates, and helper macros such as `REG_READ`, `REG_WRITE`, `MS`, and `SM`.
- Includes `<linux/export.h>` for `EXPORT_SYMBOL`.
- Relies on hardware register definitions for `AR_ISR*`, `AR_INTR_*`, queue interrupt status fields, descriptor control/status bitfields, and `AR_CR`.
- Uses ath9k debug/error infrastructure through `ath9k_hw_common()` and `ath_dbg()`.

## Integration Points

- The generic ath9k core calls the installed `ath_hw_ops` methods after `ar9002_hw_attach_mac_ops()` runs during hardware attach.
- The interrupt path integrates with the driver ISR/tasklet flow by returning `ATH9K_INT_*` bits and populating `ah->intr_txqs`, `ah->intr_gen_timer_trigger`, and `ah->intr_gen_timer_thresh`.
- The TX queue path passes `struct ath_tx_info` descriptors into `set_txdesc` and later consumes `struct ath_tx_status` from `proc_txdesc`.
- `ath9k_hw_setuprxdesc()` is exported for RX setup paths that need to prepare hardware descriptors outside this file.

## Risks

- Interrupt clearing differs between RAC and non-RAC hardware. Clearing the wrong register sequence could lose interrupts or leave interrupt storms active.
- The sync interrupt path can mark fatal hardware errors and resets host interface state for RADM completion timeouts; changes here can affect PCI/host recovery behavior.
- Descriptor fields are hardware-owned memory. Missing `READ_ONCE()`/`WRITE_ONCE()` or changing write order can expose torn or stale fields to DMA.
- Aggregate TX handling depends on exact `AGGR_BUF_*` state. Misprogramming `AR_IsAggr`, `AR_MoreAggr`, delimiters, or rate-series fields would break A-MPDU transmission and block-ack accounting.
- `AR_SREV_9285()` extra descriptor words and AR9100 special interrupt behavior are revision-specific; removing them would regress those chips.

## Test/Build Signals

- Build signal: this file must compile with descriptor bitfield macros and attach cleanly through `ath_hw_ops`.
- Runtime signal: interrupts should produce RX/TX/beacon/timer events without spurious `0xffffffff` reads or stuck status bits.
- TX signal: completed descriptors should report ACK, retries, BA bitmaps, underruns, RSSI, EVM, final rate, and sequence number consistently with observed traffic.
- RX signal: descriptors prepared by `ath9k_hw_setuprxdesc()` should be accepted by hardware and produce receive completions with expected buffer sizes.
- Recovery signal: FIFO/data/delimiter underruns should call `ath9k_hw_updatetxtriglevel()` and fatal sync causes should request reset through `ATH9K_INT_FATAL`.
