# Research: sources/linux/sound/soc/fsl/fsl_xcvr.c

## Purpose

This file implements the NXP XCVR ALSA SoC CPU DAI driver for audio transceiver hardware supporting SPDIF, ARC RX, and eARC modes depending on SoC. It manages mode controls, eARC capabilities data, IEC958 channel status, timestamp controls, PHY/PLL programming through an AI bus, firmware loading into local RAM, DMA FIFO setup, IRQ handling, reset recovery, and runtime PM.

## Important APIs/Data Structures

- `struct fsl_xcvr_soc_data` records firmware name, SPDIF-only mode, eDMA use, PHY presence, and PLL register version.
- `struct fsl_xcvr` holds regmaps for main/PHY/PLL registers, clocks, reset control, active stream mask, mode/ARC mode, RAM address, DMA params, IEC958 RX/TX status, eARC capability data, reset work, spinlock, and constrained SPDIF rates.
- Mode controls include `XCVR Mode`, `ARC Mode`, and `Capabilities Data Structure`; write access is dynamically enabled/disabled around active streams.
- Timestamp controls use `FSL_ASOC_*` helper macros from `fsl_utils.h`.
- `fsl_xcvr_ai_read/write` implement indirect PHY/PLL register access and back regmap instances for PHY and PLL windows.
- DAI ops include `probe`, `prepare`, `startup`, `shutdown`, and `trigger`.
- `irq0_isr` handles new channel status, user data, mute, FIFO, ARC/eARC mode, DMA, CMDC, and preamble-related interrupts.

## Control Flow

Probe obtains clocks (`ipg`, `phy`, `spba`, `pll_ipg`) and optional PLL parent clocks, builds SPDIF-only rate constraints, maps RAM and registers, initializes main/PHY/PLL regmaps, obtains reset control, requests IRQ0, locates RX/TX FIFO resources for DMA addresses, enables PM runtime with regcache-only mode, registers dmaengine PCM and the ASoC component/DAI, initializes reset work and spinlock.

DAI probe initializes DMA data and adds controls. Startup rejects concurrent same-direction streams, applies eDMA period constraints, applies mode-specific channel/rate constraints, marks the stream active, and disables mode controls for configurable SoCs while streaming. Prepare configures SPDIF/ARC/eARC datapath behavior: TX uses audio PLL and frame formatting, SPDIF/ARC RX configures RX datapath and PHY PLL at the fixed SPDIF RX frequency, and eARC clears CMDC reset and selects TX/RX mode. Trigger holds a spinlock, asserts datapath reset, starts TX data or CMDC TX when needed, enables DMA and IRQs, then releases reset; stop disables DMA/IRQs and clears transmit start/CMDC state. Shutdown clears stream state, re-enables controls when idle, disables eARC IRQs, clears SPDIF mode, and resets CMDC for eARC. Runtime resume asserts/deasserts reset, enables clocks, syncs regmaps, optionally loads firmware into paged RAM, releases the M0+ core, and waits for initialization; suspend may assert core reset, switches regmaps to cache-only, and disables clocks.

## Dependencies

The driver depends on Linux firmware loading, common clock, reset controller, regmap including custom bus callbacks, platform resource/IRQ APIs, workqueues, PM runtime, bit reversal, ALSA SoC/dmaengine APIs, PCM IEC958 helpers, `fsl_xcvr.h`, `fsl_utils.h`, and `imx-pcm.h`.

## Integration Points

Device tree compatible strings select i.MX8MP, i.MX93, or i.MX95 behavior. Firmware files `imx/xcvr/xcvr-imx8mp.bin` and `imx/xcvr/xcvr-imx95.bin` are required on firmware-backed SoCs. Machine drivers see a single DAI with IEC958 subframe format and mode-dependent constraints. Userspace controls can select SPDIF/ARC/eARC modes, ARC electrical mode, eARC capability data, IEC958 playback/capture status, and timestamp counters. DMA engine integration uses named `rxfifo` and `txfifo` resources.

## Risks

Mode-dependent behavior is broad: SPDIF-only SoCs constrain rates based on PLL availability and hide mode controls, while firmware-backed SoCs rely on RAM pages, M0+ reset sequencing, and capability data placement. PHY/PLL programming uses indirect AI transactions with timeout polling; failures can leave clocks or PHY state partially configured. Channel-status handling differs depending on firmware presence and bit-reverses 32-bit chunks in place. Trigger and reset work share a spinlock to protect datapath reset against IRQ-scheduled recovery. Firmware size is capped at 16 KiB and assumes IPG clock is running during RAM writes. Controls are disabled while streams are active by manipulating ALSA control access bits, which must stay synchronized with stream state.

## Test/Build Signals

Build validation requires XCVR register definitions, firmware loader, reset, clocks, regmap, dmaengine PCM, ASoC, and PM runtime support. Runtime validation should cover SPDIF playback/capture on SPDIF-only SoCs, ARC RX and eARC modes where available, mode-control enable/disable around streams, eARC capability data writes before firmware load, IEC958 channel status get/put, timestamp controls, suspend/resume, firmware absence/error handling, PHY/PLL AI timeouts, and IRQ-triggered RX reset recovery. Useful error signals include missing clocks/resources, firmware request or size errors, regcache sync failures, failed PLL frequency selection, AI timeout messages, and preamble mismatch IRQs scheduling reset work.
