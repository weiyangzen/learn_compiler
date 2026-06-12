# Research: sources/linux/sound/soc/stm/stm32_spdifrx.c

## Purpose

This file implements the STM32H7 S/PDIF receiver ALSA SoC driver. It captures S/PDIF audio through DMA engine PCM, exposes ALSA IEC958 controls for channel-status and user bits, manages synchronization and error recovery in the hardware receiver, and integrates with clock, reset, regmap, IRQ, and system PM services.

## Important APIs/data structures

- Register definitions cover `STM32_SPDIFRX_CR`, `IMR`, `SR`, `IFCR`, `DR`, `CSR`, `DIR`, and hardware ID/version registers.
- `struct stm32_spdifrx_data` stores platform device, MMIO/regmap state, completion for control-bit capture, kernel clock, PCM DMA parameters, active substream, auxiliary DMA channel/buffer for CSR capture, physical base, locks, channel-status/user-bit buffers, IRQ, and a synchronization refcount.
- `stm32_spdifrx_dma_complete()` parses DMA-captured CSR words, finds start-of-block, and fills `cs[]` and `ub[]`.
- `stm32_spdifrx_start_sync()` and `stm32_spdifrx_stop()` reference-count hardware synchronization/reception and manage interrupt masks and status clearing.
- `stm32_spdifrx_iec_ctrls` exposes IEC958 capture and user-bit controls; `stm32_spdifrx_ctrls` exposes input and channel-status channel selection.
- `stm32_spdifrx_dai[]` defines a capture-only DAI with 1 to 2 channels, 8 kHz to 192 kHz rates, and S16_LE/S32_LE formats.
- `stm32_h7_spdifrx_regmap_conf` defines register access and flat cache behavior.

## Control flow

Probe allocates state, initializes completion and locks, parses OF resources, initializes a clocked MMIO regmap, requests the IRQ, resets the hardware if a reset controller exists, registers DMA engine PCM, registers the SoC component/DAI, registers the auxiliary `rx-ctrl` DMA channel used for CSR capture, optionally logs the hardware version, and enables runtime PM.

During DAI probe, the driver sets the receive FIFO DMA address and registers DMA data and controls. `startup` records the active substream and enables `kclk`. `hw_params` selects packed format for 16-bit samples or left-aligned format for 32-bit samples and configures DMA bus width to 4 bytes. `trigger` enables overrun interrupt, receive DMA, and synchronization on start/resume; stop/suspend calls `stm32_spdifrx_stop()`. `shutdown` clears the active substream and disables the clock.

The IRQ handler computes active flags from SR and IMR, clears interrupt flags, enables full reception after synchronization done, retries synchronization for sync/frame/timeout errors while still syncing, disconnects a running PCM stream on unrecoverable errors, and stops with XRUN on parity or overrun errors. IEC958 control reads run a short auxiliary DMA transfer from the CSR register, start synchronization, wait up to 100 ms for completion, then return captured status/user bytes.

## Dependencies

The driver depends on Linux platform/OF APIs, regmap MMIO with clock support, common clock framework, optional reset controller, DMA engine and ALSA DMA buffer helpers, ALSA SoC DAI/control APIs, completions, spinlocks, IRQs, and system PM regcache support.

## Integration points

- Device tree compatible `st,stm32h7-spdifrx` selects the H7 regmap config.
- Required platform resources are MMIO resource 0, IRQ 0, `kclk`, and DMA channels for normal PCM capture plus `rx-ctrl` for control-bit capture.
- ALSA machine drivers consume the capture DAI and the component named `stm32-spdifrx`.
- Userspace control integration is through IEC958 capture default, IEC958 user-bit capture default, input selector, and channel-status channel selector controls.

## Risks

- Control-bit retrieval depends on an auxiliary DMA channel and an allocated DMA buffer; failure leaves IEC958 controls unable to refresh live data.
- The sync reference count is shared by stream capture and control-data capture, so unbalanced start/stop paths would leave hardware enabled or disabled prematurely.
- IRQ error handling distinguishes synchronization retry from stream disconnect; incorrect state detection could hide signal loss or stop valid streams.
- `hw_params` accepts only 16-bit and 32-bit PCM widths, rejecting other ALSA formats even if hardware might have raw support.
- Register definitions are critical; typos in masks/shifts would fail at build time or misprogram control fields.

## Test/build signals

Build should compile with DMA engine PCM, ALSA SoC, regmap, reset, and OF support. Probe should succeed only with `kclk`, IRQ, MMIO, and `rx-ctrl` DMA available. Runtime validation should cover S16_LE and S32_LE capture, missing-signal synchronization timeout, parity/overrun XRUN handling, IEC958 control reads, and suspend/resume regcache synchronization.
