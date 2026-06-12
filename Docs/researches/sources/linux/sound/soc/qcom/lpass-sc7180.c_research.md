# Research: sources/linux/sound/soc/qcom/lpass-sc7180.c

## Purpose

This file provides SC7180-specific LPASS CPU DAI support. It defines the SC7180 MI2S and HDMI/DP DAI capabilities, clock initialization and PM hooks, DMA channel allocation policy, and a detailed `struct lpass_variant` register map consumed by the shared LPASS CPU and platform drivers.

## Important APIs/data structures

- `sc7180_lpass_cpu_dai_driver[]` exposes Primary MI2S playback/capture, Secondary MI2S playback, and HDMI/DP playback DAIs with constrained rates, formats, and channel counts.
- `sc7180_lpass_alloc_dma_channel()` allocates normal RDMA/WRDMA channels from `dma_ch_bit_map` and HDMI RDMA channels from `hdmi_dma_ch_bit_map`.
- `sc7180_lpass_free_dma_channel()` clears the corresponding channel bitmap.
- `sc7180_lpass_init()` bulk-gets and enables clocks named in the variant's `clk_name` array.
- `sc7180_lpass_exit()`, `sc7180_lpass_dev_suspend()`, and `sc7180_lpass_dev_resume()` manage the same clock bulk for remove and system sleep.
- `sc7180_data` defines LPAIF, HDMI RDMA, WRDMA, IRQ, HDMI TX, DP metadata, stream, VBIT, parity, and clock/DAI-name fields.
- `sc7180_lpass_cpu_platform_driver` binds `qcom,sc7180-lpass-cpu` to shared LPASS probe/remove/shutdown.

## Control flow

Probe matches the device-tree compatible and passes `sc7180_data` to the shared LPASS CPU probe. The init hook allocates a clock bulk array, copies variant clock names into it, gets the clocks, and enables them. Streams opened through `lpass-platform.c` call the allocation hook: DP playback uses HDMI RDMA, normal playback uses the first free RDMA channel, and capture uses the first free WRDMA channel starting at `wrdma_channel_start`. On close, the shared platform code calls the free hook. System suspend disables clocks and resume enables them again.

## Dependencies

The file depends on Linux clock, PM, platform, and ASoC APIs; dt-bindings from `sc7180-lpass.h`; LPASS register macros; and common LPASS types and DAI ops from `lpass.h`. It expects HDMI/DP DAI ops and CPU DAI ops to be provided by shared LPASS code.

## Integration points

The variant table drives `lpass-platform.c` regmap field allocation and DMA/IRQ address calculations. The DAI driver array integrates with ASoC machine links by id and name. The clock names must match device-tree clock provider names. HDMI fields integrate with `lpass-hdmi.h` structures embedded in `struct lpass_data`.

## Risks

SC7180 is tightly constrained to 48 kHz stereo for exposed DAIs; machine drivers expecting broader formats will fail negotiation. DMA bitmap allocation assumes channel counts and start offsets in the variant table are correct. Clock enable failures abort initialization, but runtime PM/system sleep depends on the same bulk remaining valid. HDMI register addresses are hard-coded in the variant and must match the exact SC7180 LPASS integration.

## Test/build signals

Build signals include successful resolution of SC7180 dt-binding DAI ids, shared LPASS ops, and HDMI structures. Runtime signals include successful probe with three clocks (`pcnoc-sway-clk`, `audio-core`, `pcnoc-mport-clk`), working 48 kHz Primary/Secondary MI2S and HDMI playback links, correct DMA channel reuse after close, and clean suspend/resume clock transitions.
