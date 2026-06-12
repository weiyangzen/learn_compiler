# Research: sources/linux/sound/soc/loongson/loongson_dma.h

## Purpose

This header exposes the custom Loongson PCI I2S PCM component implemented in `loongson_dma.c`.

## Important APIs and Data Structures

- `extern const struct snd_soc_component_driver loongson_i2s_component` is the only exported declaration.
- The include guard is `_LOONGSON_DMA_H`.

## Control Flow

There is no runtime logic; the header allows the PCI bus glue to register the DMA component driver.

## Dependencies

It includes `<sound/soc.h>` for `struct snd_soc_component_driver`.

## Integration Points

`loongson_i2s_pci.c` includes this header to register the custom PCM/DMA component with the shared I2S DAI.

## Risks

The symbol name overlaps conceptually with the platform driver's component naming, so include users must pair it only with the custom PCI DMA path.

## Test and Build Signals

Successful PCI I2S builds verify this declaration resolves to the exported component in `loongson_dma.c`.
