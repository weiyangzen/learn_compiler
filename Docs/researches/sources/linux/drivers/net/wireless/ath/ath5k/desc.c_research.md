# Research: sources/linux/drivers/net/wireless/ath/ath5k/desc.c

## Purpose

This file implements ath5k hardware descriptor setup and completion parsing. It abstracts AR5210/AR5211 two-word TX descriptors, AR5212 four-word TX descriptors with multi-rate retry, common RX descriptor setup, generation-specific RX/TX status parsing, and runtime selection of descriptor callbacks.

## Important APIs/Data Structures

- `ath5k_hw_setup_rx_desc()` initializes RX control descriptors.
- `ath5k_hw_setup_mrr_tx_desc()` fills AR5212 multi-rate retry fields for secondary retry series.
- `ath5k_hw_init_desc_functions()` assigns `ah->ah_setup_tx_desc`, `ah->ah_proc_tx_desc`, and `ah->ah_proc_rx_desc`.
- Local setup helpers `ath5k_hw_setup_2word_tx_desc()` and `ath5k_hw_setup_4word_tx_desc()` encode generation-specific TX control fields.
- Local status helpers parse `struct ath5k_tx_status` and `struct ath5k_rx_status` from hardware descriptor status words.

## Control Flow

- During attach, `ath5k_hw_init_desc_functions()` checks `ah->ah_version` and assigns two-word callbacks for AR5210/AR5211 or four-word/5212 callbacks for AR5212.
- TX submission in `base.c` calls the selected `ah_setup_tx_desc()` with frame length, header length, padding, packet type, TX power, rate, retry count, key index, antenna, flags, and RTS/CTS metadata.
- TX setup validates retry count and nonzero rate, clears descriptor status/control areas as appropriate, adjusts frame length for FCS and padding, rounds beacon buffer length to a 4-byte boundary, applies flags and encryption fields, and writes hardware control words.
- AR5212 MRR setup optionally adds retry series 1 through 3 if rates and try counts are valid.
- TX completion processing returns `-EINPROGRESS` until the hardware done bit appears, then extracts timestamp, retries, sequence, RSSI, antenna, final series, and error flags.
- RX setup clears the RX descriptor and writes buffer length plus optional interrupt request.
- RX status processing returns `-EINPROGRESS` until done, then extracts data length, RSSI, rate, antenna, more-fragment flag, receive timestamp, key index, and CRC/PHY/FIFO/decrypt/MIC error status.

## Dependencies

- `ath5k.h` supplies public RX/TX status structures, packet types, key invalid constants, register field helpers, hardware version fields, and function pointer members.
- `desc.h` supplies the DMA-visible descriptor structures and bit masks used in every encoder/parser.
- `reg.h` and `debug.h` provide register definitions and diagnostics.
- ANI integration appears in AR5212 RX parsing: software reports PHY errors via `ath5k_ani_phy_error_report()` when hardware PHY error counters are not available.

## Integration Points

- `attach.c` calls `ath5k_hw_init_desc_functions()` before RX/TX rings are used.
- `base.c` allocates DMA descriptor memory, sets `ds_link` and `ds_data`, and calls these helpers through `struct ath5k_hw` callbacks for every RX/TX/beacon path.
- `debug.c` uses the same processing callbacks to print descriptor state.
- Hardware queue and DMA modules consume the descriptor link/data fields that this file prepares or parses.

## Risks

- A zero TX rate with nonzero retries can make hardware continuously transmit noise; the file explicitly validates primary and MRR rates to prevent that.
- Descriptor field widths are strict; frame length, buffer length, key index, retry counts, and duration values must fit hardware masks.
- Generation-specific fields differ subtly between AR5210, AR5211, and AR5212; using the wrong callback set would corrupt descriptors or misread status.
- RX timestamp width differs on older hardware, and comments note a 13-bit versus 15-bit assumption that can affect TSF extension.
- DMA status words can be updated by hardware concurrently, so AR5212 paths use `READ_ONCE()`; similar care is needed for any future status parsing changes.

## Test/Build Signals

- Build signal: descriptor callbacks must compile for all supported ath5k hardware versions.
- Runtime signal: TX queueing should reject invalid zero-rate descriptors with warnings rather than programming hardware.
- Runtime signal: successful TX ACK reporting, retry counts, RX rate/RSSI, MIC/decrypt/CRC error reporting, and ANI PHY error accounting validate status parsing.
- Failure signal: repeated `error in processing rx descriptor`, TX completion stalls, or malformed rates/status in mac80211 indicate descriptor format or callback mismatches.
