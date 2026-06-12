# Research: sources/linux/sound/soc/ux500/ux500_msp_i2s.c

## Purpose

`ux500_msp_i2s.c` is the register-level MSP I2S/PCM controller implementation. It programs protocol descriptors, bit-clock generation, multichannel slot masks, DMA enables, FIFO flushing, stream enable/disable, and MMIO setup for Ux500 MSP hardware.

## Important APIs/Data Structures

- `prot_descs[]` contains default protocol descriptors for I2S, PCM, and companded PCM.
- `set_prot_desc_tx()` and `set_prot_desc_rx()` encode `struct msp_protdesc` into transmit/receive configuration registers.
- `configure_protocol()`, `setup_bitclk()`, `configure_multichannel()`, and `enable_msp()` implement the main hardware setup sequence.
- Public functions are `ux500_msp_i2s_init_msp()`, `ux500_msp_i2s_cleanup_msp()`, `ux500_msp_i2s_open()`, `ux500_msp_i2s_close()`, and `ux500_msp_i2s_trigger()`.

## Control Flow

Initialization allocates `struct ux500_msp`, maps the MMIO resource, records the data-register DMA address, and starts in idle state. Open validates direction and busy state, updates the global configuration register from the requested config, enables protocol/bit-clock/multichannel/DMA/frame generation, flushes FIFOs, and marks the controller configured.

Trigger start sets TX or RX enable in `MSP_GCR`; trigger stop disables the matching direction and DMA/interrupt bits. Close disables the requested direction and, when no directions remain busy, turns off sample-rate/frame generators and clears the main protocol, DMA, SRG, multichannel, and slot-enable registers.

## Dependencies

The file depends on platform resources, MMIO accessors, delays, ALSA trigger constants, and the register/structure definitions in `ux500_msp_i2s.h`. It is driven by `ux500_msp_dai.c`, which supplies `struct ux500_msp_config`.

## Integration Points

The DAI layer calls `open()` during prepare, `trigger()` during ALSA trigger callbacks, and `close()` at shutdown. The DMA platform uses `msp->tx_rx_addr` as the source/destination bus address. Machine drivers indirectly affect this file by setting DAI format and TDM slot masks before the DAI layer builds the config.

## Risks

`enable_msp()` calls `configure_protocol()` and `setup_bitclk()` without checking their return values, so invalid protocol or divisor errors may not stop setup. In `disable_msp()`, `disable_rx` is computed with `dir & MSP_DIR_TX`, which appears to prevent RX-only close from using the combined TX/RX branch. Bit-clock divisor calculation can underflow if an invalid config yields `sck_div == 0`. Busy-direction state is updated before later open failures and is not rolled back on all error paths.

## Test/Build Signals

Runtime validation should exercise I2S and DSP_A/B configurations, TX and RX open/trigger/close paths, multichannel TDM masks, FIFO flushes, and DMA enable bits. Build validation requires all register macros and `struct ux500_msp_config` fields from `ux500_msp_i2s.h`.
