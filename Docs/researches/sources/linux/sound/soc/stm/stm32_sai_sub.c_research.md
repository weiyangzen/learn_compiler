# Research: sources/linux/sound/soc/stm/stm32_sai_sub.c

## Purpose

This file implements the ALSA SoC platform driver for one STM32 SAI sub-block, either A or B. It exposes playback or capture CPU DAI instances, configures TDM/I2S-style framing or S/PDIF playback, manages SAI kernel and master clocks, initializes DMA engine PCM, handles shared SAI interrupts, and participates in system sleep register-cache handling.

## Important APIs/data structures

- `struct stm32_sai_sub_data` is the main per-sub-block state. It stores regmap, DMA parameters, copied DAI driver, parent `stm32_sai_data`, clock handles, physical FIFO address, stream direction, master/SPDIF/sync flags, frame/slot/data sizing, IEC958 status, and locks.
- `stm32_sai_sub_regmap_config_f4` and `stm32_sai_sub_regmap_config_h7` define accessible register ranges. H7-capable sub-block A can expose PDM registers.
- `snd_pcm_iec958_*` and `iec958_ctls` implement S/PDIF channel-status controls for playback.
- `struct stm32_sai_mclk_data` plus `mclk_ops` expose an optional child MCLK provider through the common clock framework.
- `stm32_sai_playback_dai` and `stm32_sai_capture_dai` define 1 to 16 channel DAIs, continuous 8 kHz to 192 kHz rates, and S8/S16_LE/S32_LE formats.
- `stm32_sai_pcm_config` and `stm32_sai_pcm_config_spdif` register DMA engine PCM hardware constraints; the S/PDIF variant also uses `stm32_sai_pcm_process_spdif()`.

## Control flow

Probe allocates `stm32_sai_sub_data`, gets parent SAI data from the device parent, chooses the SAI clock-rate strategy, parses device-tree properties, requests the shared parent IRQ, registers DMA engine PCM, registers the component/DAI, and enables runtime PM. Device-tree parsing maps registers, determines playback versus capture from `dma-names`, enables S/PDIF playback when `st,iec60958` is present, resolves internal or external synchronization from `st,sync`, gets `sai_ck`, prepares the parent bus clock, and optionally registers or gets MCLK.

At DAI probe time the driver sets DMA FIFO address/maxburst and configures direction and synchronization bits. `set_fmt` configures protocol, clock polarity, frame polarity/offset, master/slave mode, and S/PDIF protocol mode. `set_tdm_slot` records and writes slot count, width, and masks. `startup` binds the active substream, enables clocks, clears pending status, enables relevant error interrupts, and applies runtime constraints. `hw_params` derives data size, programs slots/frame for non-SPDIF streams, sets IEC958 sample-rate status for SPDIF, applies sample format and data register layout, and configures clocks when the SAI is master. `trigger` enables or disables DMA and SAI, resetting the S/PDIF frame counter on stop. `shutdown` disables interrupts/clocks and releases exclusive clock rates.

The IRQ handler reads SR and IMR, clears all SAI flags, reports underrun/overrun, wrong clock, codec-not-ready, and frame-sync errors, and stops the active PCM stream on XRUN or disconnect. Suspend marks the regmap cache dirty under the parent bus clock; resume reenables cache sync.

## Dependencies

The driver depends on ALSA SoC DAI/component APIs, DMA engine PCM, regmap MMIO, common clock framework, platform OF matching, IRQ handling, runtime/system PM, and the STM32 SAI definitions from `stm32_sai.h`. It also depends on a parent SAI platform device that supplies `struct stm32_sai_data`, the shared IRQ, parent clocks, hardware capabilities, and the optional synchronization callback.

## Integration points

- Device tree compatible strings `st,stm32-sai-sub-a` and `st,stm32-sai-sub-b` select the sub-block ID.
- `dma-names` selects playback (`tx`) or capture (`rx`) behavior.
- `st,iec60958` switches a playback sub-block into S/PDIF framing and installs IEC958 controls.
- `st,sync` links this sub-block to another SAI sub-block or external SAI instance.
- `#clock-cells` makes the sub-block an MCLK provider; otherwise the driver may consume an optional `MCLK`.
- ALSA machine drivers interact through standard DAI callbacks: `set_sysclk`, `set_fmt`, `set_tdm_slot`, `startup`, `hw_params`, `trigger`, and `shutdown`.

## Risks

- Clock-rate exclusivity is central. Shared `sai_ck` rates can conflict between sub-blocks or SAI instances, yielding `-EBUSY` or inaccurate sample rates.
- S/PDIF mode rewrites DMA samples in `stm32_sai_pcm_process_spdif()` to insert channel-status bits; incorrect frame counting or format assumptions can corrupt output.
- Synchronization parsing must reject self-references and unsupported external sync on F4 hardware.
- Register cache handling depends on explicit parent bus-clock preparation because regmap clock management is intentionally avoided.
- DMA burst is reduced for small FIFOs or `no_dma_burst`; mismatched FIFO/DMA assumptions can cause XRUNs.
- The shared IRQ path must avoid racing with shutdown; `irq_lock` guards `substream` access.

## Test/build signals

Build signals include successful module compilation with ALSA SoC, DMA engine PCM, regmap, OF, and clock support. Runtime signals include clean probe for both A and B sub-blocks, valid DAI registration names, successful playback/capture DMA startup, correct MCLK provider registration when requested, no unexpected shared IRQs while idle, and clean suspend/resume regcache sync. S/PDIF-specific validation should exercise IEC958 controls and confirm the `process` callback is used without mmap support.
