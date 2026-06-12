# Research: sources/linux/drivers/net/wireless/ath/ath5k/dma.c

## Purpose

`dma.c` implements ath5k hardware DMA and interrupt-mask control. It starts and stops receive DMA, starts and drains transmit DMA queues, manages RX/TX descriptor pointer registers, tunes the TX FIFO trigger level, maps raw hardware interrupt status into `enum ath5k_int`, and initializes/stops DMA around reset and shutdown paths.

## Important APIs/Data Structures

- `ath5k_hw_start_rx_dma()`, `ath5k_hw_get_rxdp()`, and `ath5k_hw_set_rxdp()` control the RX DMA engine and RX descriptor pointer. `ath5k_hw_set_rxdp()` refuses updates while RX is enabled.
- `ath5k_hw_start_tx_dma()`, `ath5k_hw_get_txdp()`, `ath5k_hw_set_txdp()`, and `ath5k_hw_stop_beacon_queue()` provide public TX queue DMA control. The internal `ath5k_hw_stop_tx_dma()` drains one queue.
- `ath5k_hw_update_tx_triglevel()` adjusts the transmit FIFO threshold while temporarily masking global interrupts through `ath5k_hw_set_imr()`.
- `ath5k_hw_is_intr_pending()`, `ath5k_hw_get_isr()`, and `ath5k_hw_set_imr()` are the interrupt-facing API. `ath5k_hw_get_isr()` fills `ah->ah_txq_isr_txok_all` with per-queue TX completion/error bits on QCU hardware.
- `ath5k_hw_dma_init()` sets DMA burst size and pre-enables interrupts; `ath5k_hw_dma_stop()` disables interrupts and drains RX/TX engines.
- The file is centered on `struct ath5k_hw`, especially `ah_version`, `ah_txq[]`, `ah_capabilities.cap_queues.q_tx_num`, `ah_imr`, `ah_txq_isr_txok_all`, and MAC revision fields.

## Control Flow

RX setup is simple: `ath5k_hw_start_rx_dma()` writes `AR5K_CR_RXE`, while `ath5k_hw_stop_rx_dma()` writes `AR5K_CR_RXD` and polls `AR5K_CR_RXE` with bounded delay. Descriptor pointer setters verify the engine is idle before writing hardware pointers.

TX flow splits by chip generation. AR5210 lacks QCU/DCU, so queue control is encoded through `AR5K_CR` bits and queue type (`DATA`, `BEACON`, `CAB`) selects legacy descriptor registers and beacon status handling. AR5211+ queues use QCU registers: start writes `AR5K_QCU_TXE`, stop writes `AR5K_QCU_TXD`, waits for `TXE` to clear, polls `AR5K_QUEUE_STATUS()`, and can invoke the AR2414+ quiet-period workaround to force pending frames out before reporting `-EBUSY`.

Interrupt handling first distinguishes AR5210 from PISR/SISR-capable chips. AR5210 reads `AR5K_ISR` directly and synthesizes fatal interrupts from legacy bits. Newer chips read `PISR` plus `SISR0..4`, write status bits back to clear them, preserve per-queue TX interrupt detail, expand beacon-related secondary bits into abstract ath5k interrupt bits, and logs ratelimited unknown status. `ath5k_hw_set_imr()` disables global card interrupts before programming masks, writes either legacy `AR5K_IMR` or newer `AR5K_PIMR`/`AR5K_SIMR2`, updates `ah->ah_imr`, and reenables interrupts if requested.

DMA initialization is reset-path support: AR5211+ sets TX/RX DMA sizes to 128-byte bursts and reapplies the interrupt mask. Stop first masks interrupts, stops RX DMA, clears pending status, then attempts to stop every possible TX queue, ignoring inactive queue errors.

## Dependencies

- Includes `ath5k.h`, `reg.h`, and `debug.h`.
- Depends on register helpers and bit macros such as `ath5k_hw_reg_read()`, `ath5k_hw_reg_write()`, `AR5K_REG_READ_Q()`, `AR5K_REG_WRITE_Q()`, `AR5K_REG_ENABLE_BITS()`, and `AR5K_REG_WRITE_BITS()`.
- Uses kernel delay and error conventions: `udelay()`, `-EINVAL`, `-EIO`, `-EBUSY`, `-ENODEV`.
- Relies on queue definitions and capabilities maintained by queue setup code outside this file, especially `ah->ah_txq[]` and QCU/DCU register definitions.

## Integration Points

- Reset code calls `ath5k_hw_dma_init()` after hardware initialization; stop paths in base code call `ath5k_hw_dma_stop()`.
- The interrupt handler calls `ath5k_hw_is_intr_pending()` and `ath5k_hw_get_isr()`; returned abstract interrupt bits drive tasklets and recovery logic.
- TX path code uses descriptor pointer and DMA start APIs after descriptors are prepared.
- Beacon logic uses `ath5k_hw_stop_beacon_queue()` for beacon queue teardown.
- Queue reset/configuration code outside this file programs per-queue interrupt masks; this file preserves and interprets them.

## Risks

- Stop paths rely on hardware polling and bounded delays; hung DMA returns `-EBUSY`, and comments note some stuck frames require a full reset.
- AR5210 special handling has a suspicious beacon/CAB stop expression (`AR5K_CR_TXD1 & ~AR5K_CR_TXD1`) and a TODO for success verification.
- Interrupt clear ordering is delicate: PISR contains ORed SISR-derived bits, so clearing the wrong register bits can lose per-queue interrupts.
- TX trigger updates temporarily mask interrupts and must restore the previous mask exactly.
- Descriptor pointers are physical addresses; callers must ensure descriptors are valid, aligned, and not changed while engines are active.

## Test/Build Signals

- Compile coverage should validate register macro names, chip-version conditionals, and exported prototypes in `ath5k.h`.
- Runtime signals include DMA debug messages for RX stop failures, TX queue drain failures, and unknown interrupt status logs.
- Hardware validation should cover AR5210 and AR5211+ separately because queue control and interrupt status paths are different.
- Stress tests should exercise reset/shutdown under TX load, beacon queue stop, RX DMA stop, interrupt storms, and TX underrun-triggered FIFO threshold changes.
