# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_mac.c

## Purpose

`ar9003_mac.c` implements AR9003 MAC operations for ath9k, centered on EDMA descriptor setup, interrupt decoding, TX status-ring processing, RX status decoding, and status-ring initialization. It attaches these routines into the common `ath_hw_ops` table and exports EDMA helper functions used by the ath9k driver layers.

## Important APIs/Data Structures

- `ar9003_hw_attach_mac_ops(struct ath_hw *hw)`: installs AR9003 MAC callbacks into `struct ath_hw_ops`.
- `ar9003_set_txdesc()`: converts `struct ath_tx_info` into an `struct ar9003_txc` transmit control descriptor, including buffer addresses/lengths, descriptor checksum, rate tries, aggregation flags, encryption fields, RTS/CTS data, PAPRD chain mask, and per-rate transmit powers.
- `ar9003_hw_get_isr()`: maps AR9003 interrupt registers into `enum ath9k_int` bits and handles synchronous fatal causes.
- `ar9003_hw_proc_txdesc()`: consumes the next `struct ar9003_txs` entry from the TX status ring and fills `struct ath_tx_status`.
- `ath9k_hw_process_rxdesc_edma()`: decodes `struct ar9003_rxs` receive status into `struct ath_rx_status`.
- `ath9k_hw_set_rx_bufsize()`, `ath9k_hw_addrxbuf_edma()`, `ath9k_hw_reset_txstatus_ring()`, and `ath9k_hw_setup_statusring()`: exported EDMA setup helpers.
- `ar9003_calc_ptr_chksum()` and `ar9003_hw_set_desc_link()`: maintain descriptor pointer checksum when a link pointer changes.

## Control Flow

TX descriptor setup begins in `ar9003_set_txdesc()`. It writes descriptor identity, queue, link, buffer addresses, buffer lengths, and pointer checksum. First or last segment descriptors receive rate retry/duration/rate fields; middle fragments clear most frame-control fields and may set `AR_TxMore`. First descriptors receive frame length, VMF/VEOL/key/RTS/CTS/aggregation/PAPRD/encryption/rate flag fields and per-rate power fields. Writes use `WRITE_ONCE()` for hardware-shared memory fields.

Interrupt handling starts by reading async cause and, when a MAC interrupt is indicated and RTC is on, `AR_ISR`. It also reads sync cause. Beacon misc secondary bits are remapped from `AR_ISR_S2`; RAC-capable devices use read-and-clear registers, while non-RAC devices explicitly write status registers back to clear interrupts. RX/TX mitigation bits, RXLP/RXHP, TXOK/TXERR/TXEOL, generic timers, BB watchdog, MCI, PCI fatal/PERR, RADM completion timeout, and local timeout are all translated into ath9k interrupt flags.

TX completion processing reads the status ring at `ah->ts_tail`. If `AR_TxDone` is not set, it returns `-EINPROGRESS`. Otherwise it advances the ring tail, validates descriptor identity, fills rate index, sequence number, TID, QCU, descriptor ID, timestamp, BA bitmap, retry counters, RSSI fields, and error flags. FIFO/data/delim underruns also raise the TX trigger level. The consumed status entry is zeroed.

RX EDMA processing checks `AR_RxDone`, validates the descriptor vendor ID and that the descriptor is a status descriptor, then fills length, timestamp, RSSI, key index, rate, aggregation flags, antenna, SGI/STBC/bandwidth, and EVM values. It maps delimiter CRC, decrypt busy, CRC/decrypt/MIC/PHY/key-miss errors to ath9k status flags, with special handling for `ATH9K_PHYERR_OFDM_RESTART` on non-final A-MPDU subframes.

Status-ring setup stores the physical/virtual ring bounds in `ath_hw`, zeroes the ring, logs the range, and writes `AR_Q_STATUS_RING_START` and `AR_Q_STATUS_RING_END`.

## Dependencies

This file includes `hw.h`, `ar9003_mac.h`, and `ar9003_mci.h`. It depends on descriptor layouts from `ar9003_mac.h`, register and bitfield macros from ath9k headers, common operation-table accessors, and MCI interrupt helpers. It uses kernel helpers and conventions including `READ_ONCE()`, `WRITE_ONCE()`, `memset()`, `EXPORT_SYMBOL()`, and standard negative errno values such as `-EINPROGRESS`, `-EIO`, and `-EINVAL`.

## Integration Points

- `ar9003_hw_attach_mac_ops()` is called by `ar9003_hw_attach_ops()` to connect MAC callbacks into the AR9003 hardware instance.
- TX path code supplies `struct ath_tx_info`; this file turns it into DMA-visible AR9003 descriptors.
- RX path code passes EDMA status buffers to `ath9k_hw_process_rxdesc_edma()` to obtain common `struct ath_rx_status`.
- Interrupt service paths call `ops->get_isr` to translate hardware state into ath9k interrupt flags.
- TX completion paths call `ops->proc_txdesc` and consume the status ring configured by `ath9k_hw_setup_statusring()`.
- MCI coexistence integration appears in async interrupt mask construction and ISR post-processing.

## Risks

- Descriptor fields are hardware contracts. Incorrect bit placement, descriptor length, checksum, or aggregation flags can cause DMA failure or malformed transmissions.
- `ar9003_hw_set_desc_link()` updates the link and checksum without `WRITE_ONCE()`, unlike initial descriptor setup; callers must ensure proper ordering and ownership.
- Interrupt clearing differs for RAC and non-RAC devices. Clearing the wrong status bits or failing to flush writes with a readback can cause interrupt storms or lost events.
- TX status ring processing assumes `ah->ts_tail`, `ah->ts_size`, and `ah->ts_ring` are valid and synchronized with hardware.
- RX descriptor decoding contains nuanced A-MPDU delimiter/PHY error logic; simplifying it can misclassify valid subframes or suppress real PHY errors.
- Buffer size and RXDP helpers write raw registers and rely on callers to pass queue-appropriate values.

## Test/Build Signals

- Build should cover EDMA-enabled ath9k paths and exported symbol references.
- Runtime TX tests should include single-buffer, multi-buffer, encrypted, no-ack, RTS/CTS, aggregate first/middle/last, PAPRD, and underrun cases.
- RX tests should include normal frames, encrypted frames, A-MPDU subframes, delimiter CRC errors, PHY errors, key misses, SGI/STBC/HT40 frames, and invalid descriptor IDs.
- Interrupt tests should cover RAC and non-RAC behavior, RX/TX mitigation, generic timers, BB watchdog, MCI interrupts, and PCI fatal/timeout sync causes.
