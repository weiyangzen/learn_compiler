# Research: sources/linux/sound/soc/renesas/siu.h

## Purpose
This header defines the shared Renesas SuperH SIU types, firmware layout, PCM constraints, register offsets, and cross-file APIs used by `siu_dai.c` and `siu_pcm.c`.

## Important APIs/data structures
`struct siu_firmware` mirrors the `siu_spb.bin` firmware image with PRAM, XRAM/YRAM coefficient storage, and up to 32 `struct siu_spb_param` entries. Kernel-only state includes `struct siu_info` for mapped PRAM/XRAM/YRAM/register regions and firmware copy, `struct siu_stream` for one DMA stream, and `struct siu_port` for playback/capture state, FIFO register templates, and full-duplex tracking. Public declarations include `siu_component`, `siu_i2s_data`, `siu_ports`, `siu_init_port()`, and `siu_free_port()`.

## Control flow
This header has no runtime control flow beyond inline helpers. `siu_port_info()` maps a PCM substream to `siu_ports[pdev->id]`. `siu_write32()` and `siu_read32()` perform raw MMIO access to SIU registers. Register offset macros define the addresses consumed by the DAI and PCM implementations.

## Dependencies
The kernel-only section depends on DMAEngine, interrupt, IO, SuperH DMA slave descriptors, and ALSA SoC/PCM headers. The top firmware structures are deliberately usable by both kernel and firmware-building code through fixed-width `__u32` types.

## Integration points
`siu_dai.c` uses the firmware structures, register offsets, port state, and exported port allocation APIs. `siu_pcm.c` exports the `siu_component` declared here and uses the shared stream/port structures to schedule DMA. Board/platform code selects SIU port A or B through the platform device ID.

## Risks
The header exposes global singleton-style state (`siu_i2s_data`, `siu_ports`), so multiple SIU devices would conflict. The firmware ABI is implicit in C struct layout and array sizes; changes can break `siu_spb.bin` consumers. Raw MMIO helpers do not add ordering beyond the underlying architecture primitives.

## Test/build signals
A useful build signal is that both `siu_dai.c` and `siu_pcm.c` compile with matching structure and prototype definitions. Runtime correctness depends on a valid `siu_spb.bin` matching `struct siu_firmware` and platform IDs within `SIU_PORT_NUM`.
