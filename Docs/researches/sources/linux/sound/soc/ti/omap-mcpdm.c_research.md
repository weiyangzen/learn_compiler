# Research: sources/linux/sound/soc/ti/omap-mcpdm.c

## Purpose
This is the OMAP McPDM ASoC CPU DAI driver for PDM audio links, primarily used with TWL6040/Phoenix-style codecs. It supports playback up to five channels, capture up to three channels, 88.2/96 kHz S32_LE samples with 24 significant bits, DMA setup, IRQ logging, runtime PM, suspend/resume, and downlink offset cancellation.

## Important APIs/Data Structures
`struct omap_mcpdm` stores MMIO base, IRQ, PM QoS state, per-direction latency, mutex, per-direction link mask/threshold configuration, downlink offset fields, restart flag, suspend PM count, and DMA data. `omap_mcpdm_dai_ops` supplies probe/remove, startup/shutdown, hw_params, and prepare. `omap_mcpdm_configure_dn_offsets()` is exported for machine/codec initialization.

## Control Flow
Platform probe maps resources, stores DMA addresses for downlink/uplink data registers, gets IRQ, registers the component/DAI, and registers sDMA channels `dn_link` and `up_link`. DAI probe enables runtime PM, clears control state, requests IRQ, initializes FIFO thresholds, and sets DMA data. Startup opens streams when the first DAI stream starts. `hw_params` maps channel count to link masks, sets DMA burst and latency, and marks restart if channel mask changes. Prepare applies PM QoS and starts or restarts McPDM as needed. Shutdown stops and closes hardware when no stream is active.

## Dependencies
The file depends on ASoC, DMAengine PCM, runtime PM, IRQ APIs, PM QoS, `omap-mcpdm.h`, and `sdma-pcm.h`.

## Integration Points
Machine drivers bind to the `ti,omap4-mcpdm` component and may call `omap_mcpdm_configure_dn_offsets()` during codec init. DMA channel names are `dn_link` and `up_link`. The ABE/TWL6040 machine driver uses this CPU DAI and configures trim-derived downlink offsets.

## Risks
The driver assumes stereo defaults for the opposite direction when only one stream is active, so later opposite-direction configuration can trigger a restart. Only specific rates and sample formats are supported. IRQs log FIFO conditions but do not recover. Suspend/resume manually drains/restores runtime PM active count, which is sensitive to PM state balance.

## Test/Build Signals
Build requires McPDM register macros and sDMA helper resolution. Runtime signals include IRQ request failure, FIFO debug messages, successful creation of playback/capture DAIs, and correct stream restart when channel masks change.
