# Research: sources/linux/sound/soc/loongson/loongson_i2s_plat.c

## Purpose

This file implements OF/platform probe glue for Loongson I2S controllers, pairing the shared Loongson I2S DAI with generic dmaengine PCM.

## Important APIs and Data Structures

- `loongson_pcm_hardware` and `loongson_dmaengine_pcm_config` define generic DMA PCM constraints and preallocation.
- `loongson_i2s_component_driver` adds an open callback for alignment and interleaving/MMAP constraints.
- `loongson_i2s_apbdma_config()` programs APB DMA channel routing.
- OF match supports `loongson,ls2k1000-i2s`.

## Control Flow

Probe allocates shared I2S state, configures APB DMA routing through the second resource, maps the I2S register resource, initializes regmap, fills generic dmaengine playback/capture addresses, gets and reads the controller clock, sets a 64-bit DMA mask, renames the device, registers the component/DAI, and registers dmaengine PCM. Open applies 128-byte period/buffer alignment and toggles non-interleaved or non-MMAP flags based on PCM device bits.

## Dependencies

The driver depends on OF resources, clock framework, regmap MMIO, generic dmaengine PCM, the shared Loongson I2S DAI/PM exports, and APB DMA routing registers.

## Integration Points

It provides the platform-device backend for the generic Loongson card driver and uses standard dmaengine PCM instead of the PCI custom DMA component.

## Risks

The APB DMA channel assignments are hard-coded to DMA2 TX and DMA3 RX bit positions. Device renaming to `loongson-i2s` may matter for card matching. PCM device-bit interpretation changes runtime capabilities.

## Test and Build Signals

Build with `CONFIG_SND_SOC_LOONGSON_I2S_PLATFORM` should link with common I2S and generic dmaengine PCM. Runtime signals include successful clock acquisition, DMA channel operation, and registered `loongson-i2s` DAI on matching DT nodes.
