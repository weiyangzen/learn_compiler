# Research: sources/linux/sound/soc/uniphier/aio-core.c

## Purpose
This is the common UniPhier AIO hardware programming layer. It implements ring-buffer accounting, SoC glue enablement, audio PLL programming, global and per-substream initialization, port/SRC/interface configuration, digital volume, S/PDIF stream type setup, DMA channel/ring setup, pointer synchronization, and ring IRQ helpers.

## Important APIs/Data Structures
The file operates on `struct uniphier_aio_chip`, `struct uniphier_aio`, and `struct uniphier_aio_sub` from `aio.h`. Exported/internal functions include `aio_chip_set_pll()`, `aio_chip_init()`, `aio_init()`, `aio_port_reset()`, `aio_port_set_param()`, `aio_port_set_enable()`, `aio_port_set_volume()`, `aio_if_set_param()`, `aio_oport_set_stream_type()`, `aio_src_reset()`, SRC configuration helpers, `aiodma_ch_set_param()`, `aiodma_ch_set_enable()`, `aiodma_rb_set_buffer()`, `aiodma_rb_sync()`, and IRQ helpers.

## Control Flow
The CPU/compress paths call `aio_init()` at stream open/startup to map ring/channel/port blocks. PCM and compressed prepare paths reset ports/SRCs, set port params, enable output/input ports, configure DMA interfaces, and optionally configure SRC conversion. DMA setup writes ring begin/end pointers and thresholds, initializes read/write pointers differently for output versus input, and enables the relevant ring IRQ condition. Pointer sync reads hardware pointers, adjusts software read/write offsets for mmap or copy mode, updates total counters, and writes the opposite pointer back.

## Dependencies
The file depends on regmap MMIO, ASoC PCM params helpers, `aio.h`, and `aio-reg.h` register definitions. It also relies on hardware spec data referenced through substream mapping structures.

## Integration Points
`aio-cpu.c` uses this layer for PCM DAI startup, hw_params, prepare, volume controls, suspend/resume reinitialization, and PLL setup. `aio-compress.c` uses it for compressed ring DMA, S/PDIF pass-through, stream type, and pointer handling. SoC-specific drivers provide chip specs and DAI definitions consumed by the CPU driver.

## Risks
Most functions directly program hardware registers and assume the `swm` mapping is valid. Ring buffer accounting reserves 8 bytes, so callers must respect size/threshold checks. Volume fade uses `params_rate()` and falls back to slope 1 when unset. Some SRC rate handling defaults unsupported rates to 48 kHz in one path, which may hide configuration mistakes.

## Test/Build Signals
Build success requires all register macros from `aio-reg.h` and structures from `aio.h`. Runtime signals include successful PLL programming for 36.864/33.8688 MHz, valid ring threshold setup, correct PCM/compress pointer movement, and no regmap errors during stream prepare/start.
