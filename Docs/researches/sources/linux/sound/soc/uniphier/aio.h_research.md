# Research: sources/linux/sound/soc/uniphier/aio.h

## Purpose

`aio.h` is the shared internal interface for the UniPhier AIO driver family. It defines stream names, hardware IDs, clock/PLL identifiers, IEC61937 constants, topology structures, runtime state structures, and function prototypes used by the SoC data files, CPU DAI implementation, DMA component, compressed-audio support, and register programming code.

## Important APIs/Data Structures

- `enum ID_PORT_TYPE` and `enum ID_PORT_DIR` classify AIO endpoints.
- `enum IEC61937_PC` plus frame/pause constants describe compressed IEC61937 stream types.
- `struct uniphier_aio_swmap` maps virtual selectors for DMA channels, ring buffers, interfaces, and ports.
- `struct uniphier_aio_spec`, `struct uniphier_aio_pll`, and `struct uniphier_aio_chip_spec` are the SoC topology contract.
- `struct uniphier_aio_sub` stores per-playback/capture runtime state for PCM and compressed streams, including locks, stream pointers, DMA offsets, thresholds, volume, IEC state, and compressed buffers.
- `struct uniphier_aio` and `struct uniphier_aio_chip` hold DAI-level and chip-level state.
- Function prototypes expose shared probe/remove, port, interface, source converter, DMA, ring-buffer, and compressed ops helpers.

## Control Flow

The header itself has no runtime control flow. Its inline helper `uniphier_priv()` maps an ASoC DAI to `chip->aios[dai->id]`, which is the primary path from DAI callbacks to the matching runtime state. The rest of the control flow is defined by callers that fill `struct uniphier_aio_chip_spec`, then let common probe and DAI/DMA callbacks consume those structures.

## Dependencies

The header depends on Linux types and spinlocks, ALSA PCM and SoC DAI definitions, and a forward-declared `struct platform_device`. It is included by multiple UniPhier source files and must remain compatible with both platform-data style declarations and runtime callback implementations.

## Integration Points

This file is the main ABI inside `sound/soc/uniphier`. SoC-specific files publish `uniphier_aio_chip_spec` tables using these definitions. `aio-dma.c` relies on `struct uniphier_aio_sub` fields and DMA helper prototypes. EVEA is separate codec code, but line/headphone stream names in AIO tables are intended to connect with board-level routing to codec DAIs.

## Risks

State in `struct uniphier_aio_sub` is shared by PCM and compressed paths; misuse of `substream` versus `cstream` can corrupt period/fragment handling. Offset and counter fields are 64-bit while thresholds are 32-bit, so callers must wrap thresholds carefully. The software-map model encodes hardware routing as data, which gives little type checking. `uniphier_priv()` assumes `dai->id` is a valid index into `chip->aios`.

## Test/Build Signals

Build signals include successful compilation of all UniPhier AIO objects against these declarations. Runtime signals include common probe creating AIO instances from `struct uniphier_aio_chip_spec`, DAI callbacks resolving the correct `struct uniphier_aio`, PCM and compressed streams using `struct uniphier_aio_sub` without races, and DMA/ring-buffer helpers updating offsets under the documented spinlock.
