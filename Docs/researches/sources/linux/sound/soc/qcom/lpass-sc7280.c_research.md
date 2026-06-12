# Research: sources/linux/sound/soc/qcom/lpass-sc7280.c

## Purpose

This file provides SC7280-specific LPASS CPU DAI support. It extends the SC7180-style LPASS model with CDC DMA RX/TX and VA capture DAIs, defines SC7280 register field layouts, and supplies clock, PM, and DMA-channel hooks for the shared LPASS CPU/platform framework.

## Important APIs/data structures

- `sc7280_lpass_cpu_dai_driver[]` exposes Primary/Secondary MI2S, HDMI/DP playback, CDC DMA RX playback, CDC DMA TX capture, and CDC DMA VA capture DAIs.
- `sc7280_lpass_alloc_dma_channel()` dispatches allocation by DAI id across normal RDMA/WRDMA, HDMI RDMA, RXTX codec RDMA/WRDMA, and VA WRDMA bitmaps.
- `sc7280_lpass_free_dma_channel()` clears the matching bitmap by DAI id.
- `sc7280_lpass_init()` obtains and enables the variant clock bulk; exit and PM hooks disable/enable it.
- `sc7280_data` defines normal LPAIF, RXTX, VA, HDMI, IRQ, DMA, codec-DMA, and HDMI TX/metadata field maps.
- `sc7280_lpass_cpu_platform_driver` binds `qcom,sc7280-lpass-cpu` to shared LPASS probe/remove/shutdown.

## Control flow

After device-tree match, shared LPASS probe uses `sc7280_data` and calls `sc7280_lpass_init()` to enable the single listed clock. ASoC stream open calls the DMA allocation hook. MI2S uses normal DMA bitmaps, DP uses HDMI RDMA, CDC RX uses RXTX RDMA channel space, CDC TX uses RXTX WRDMA start offsets, and VA TX uses VA WRDMA offsets. Close returns the channel to the relevant bitmap. The platform component then programs registers based on the same DAI id categories.

## Dependencies

The file depends on Linux platform, PM, and ASoC APIs, `sc7180-lpass.h` dt-binding ids, `lpass-lpaif-reg.h`, and `lpass.h`. It relies on shared LPASS CPU DAI ops, HDMI DAI ops, and CDC DMA DAI ops declared in `lpass.h`.

## Integration points

`sc7280_data` feeds `lpass-platform.c` field allocation for conventional, HDMI, RXTX, and VA DMA controls. The CDC DMA DAIs depend on low-power memory buffer setup and IRQ handling in the platform component. Clock names (`core_cc_sysnoc_mport_core`, MI2S bit clock names, and MCLK names) must match the device tree and clock providers. HDMI fields integrate with the same `lpass-hdmi.h` model used by SC7180.

## Risks

In `sc7280_lpass_alloc_dma_channel()`, the CDC DMA RX case finds a free bit in `rxtx_dma_ch_bit_map` but does not call `set_bit()` before returning; the free hook clears it later. That can allow repeated allocation of the same RX channel if multiple RX streams are opened. The file comment still says `lpass-sc7180.c`, which is harmless but misleading. CDC DMA channel counts, start offsets, and reg_field ID counts must stay aligned with `lpass-platform.c` bulk allocations and array sizes. Only selected CDC DMA ids are exposed as DAIs, while switch ranges cover broader id families.

## Test/build signals

Build signals include successful registration of all six DAIs and resolution of CDC DMA ops. Runtime signals include probe success with the listed clock, MI2S and DP playback, WCD playback/capture through RXTX codec DMA, DMIC capture through VA DMA, no duplicate channel allocation under concurrent CDC RX opens, and correct IRQ activity on LPAIF, HDMI, RXTX, and VA interrupt lines.
