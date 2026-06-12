# Research: sources/linux/drivers/net/wireless/ath/ath9k/mac.c

## Purpose

`mac.c` is the register-level MAC control implementation for ath9k. It programs TX queue state, DMA pointers, interrupt masks, RX descriptor processing, PCU receive control, beacon queue setup, and per-station TX filtering. It is a low-level hardware services file used by higher TX, RX, reset, and interrupt paths.

## Important APIs and Data Structures

- TX DMA APIs: `ath9k_hw_gettxbuf()`, `ath9k_hw_puttxbuf()`, `ath9k_hw_txstart()`, `ath9k_hw_numtxpending()`, `ath9k_hw_stop_dma_queue()`, and `ath9k_hw_abort_tx_dma()`.
- TX queue APIs: `ath9k_hw_set_txq_props()`, `ath9k_hw_get_txq_props()`, `ath9k_hw_setuptxqueue()`, `ath9k_hw_releasetxqueue()`, and `ath9k_hw_resettxqueue()`.
- RX APIs: `ath9k_hw_rxprocdesc()`, `ath9k_hw_setrxabort()`, `ath9k_hw_putrxbuf()`, `ath9k_hw_startpcureceive()`, `ath9k_hw_abortpcurecv()`, and `ath9k_hw_stopdmarecv()`.
- Interrupt APIs: `ath9k_hw_intrpend()`, `ath9k_hw_kill_interrupts()`, `ath9k_hw_disable_interrupts()`, `ath9k_hw_enable_interrupts()`, `ath9k_hw_resume_interrupts()`, and `ath9k_hw_set_interrupts()`.
- `ath9k_hw_beaconq_setup()` creates the hardware beacon TX queue.
- `ath9k_hw_set_tx_filter()` writes DCU destination filters for sleeping stations.

## Control Flow

TX queue setup maps abstract queue types to hardware queue numbers, stores queue parameters, then `ath9k_hw_resettxqueue()` writes contention windows, retry limits, ready time, burst duration, beacon/CAB/UAPSD special handling, descriptor CRC checking, and interrupt masks. TX start and stop paths manipulate QCU registers and wait for pending frame counters to drain.

RX descriptor processing checks `AR_RxDone`, copies descriptor status, extracts data length, timestamp, RSSI, key index, rate, aggregation state, antenna, GI/width/STBC flags, delimiter errors, decrypt busy, PHY/CRC/decrypt/MIC errors, key miss, and corrupt descriptor conditions. It returns `-EINPROGRESS` when hardware has not completed the descriptor.

Receive control paths abort or resume PCU receive, stop RX DMA with timeout and stuck-DMA detection, and configure the RXDP pointer. Interrupt control uses a reference count around global interrupt enable, programs async/sync interrupt registers, handles MSI priority masks, and translates `ah->imask` bits into AR_IMR/AR_IMR_S2/AR_IMR_S5 programming.

## Dependencies

The file depends on `hw.h`, `hw-ops.h`, `mac.h` register/descriptor constants, Linux export symbols, ath9k register access macros, chip revision macros, hardware capability flags, and hardware helper routines such as `ath9k_ani_reset()`, MIB counter control, and `ath9k_hw_wait()`.

## Integration Points

- `init.c` uses `ath9k_hw_beaconq_setup()` while creating software queues.
- TX code uses the queue, DMA, trigger-level, and TX filter APIs.
- `recv.c` uses RX descriptor, RXDP, PCU receive, abort, and DMA stop APIs.
- `main.c` uses interrupt functions in ISR/tasklet/reset/start/stop paths.
- Station sleep handling in `main.c` calls `ath9k_hw_set_tx_filter()`.
- The functions are exported for other ath9k variants or common code.

## Risks

- Register programming order is critical, especially around interrupt masks, MSI enable, queue reset, and RX/TX DMA abort.
- TX FIFO trigger changes must honor hardware FIFO and DMA request limits or TX can hang.
- RX status parsing must reject corrupt descriptors without dropping valid PHY error frames needed by DFS/spectral paths.
- Interrupt reference counting can leave interrupts disabled or re-enabled too early if callers mismatch disable/enable paths.
- Revision-specific conditionals for AR9100, AR9300, AR9340, AR9550, AR9531, AR9561, and MSI paths create hardware-specific regression risk.

## Test and Build Signals

Build coverage requires register definitions and hardware helper macros for all supported chip revisions. Runtime signals include successful TX queue setup/reset, working RX descriptor completion, interrupt delivery under INTx and MSI, no RX/TX DMA stop timeout logs, correct beacon queue operation, and stable suspend/resume or reset cycles without stuck interrupt state.
