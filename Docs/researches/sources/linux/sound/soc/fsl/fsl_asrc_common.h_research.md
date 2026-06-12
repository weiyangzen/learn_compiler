# Research: sources/linux/sound/soc/fsl/fsl_asrc_common.h

## Purpose

This header defines the shared ASRC abstractions used by the core ASRC DAI, the ASRC PCM DMA component, and the ASRC memory-to-memory compressed interface. It separates common pair/module state and callback contracts from the hardware register definitions in `fsl_asrc.h`.

## Important APIs and Data Structures

- Direction constants `IN` and `OUT` index DMA, format, rate, buffer, and completion arrays throughout ASRC code.
- `enum asrc_pair_index` defines ASRC pair identities and an invalid sentinel.
- `struct fsl_asrc_m2m_cap` describes supported M2M formats, channel ranges, and rate lists.
- `struct fsl_asrc_pair` is the per-stream/per-task context. It stores parent ASRC pointer, error flags, pair index, channel count, DMA descriptors/channels, IMX DMA metadata, PCM position, private pair extension, M2M completions, formats/rates, DMA buffers, and ratio-mod state.
- `struct fsl_asrc` is the module context. It stores DAI DMA data, platform/regmap/clock state, pair table, channel availability, ASRC defaults, SoC flags, and callback hooks for pair allocation, FIFO addressing, M2M setup/start/stop, suspend/resume, and capability queries.
- `fsl_asrc_component` is declared as the component driver exported by `fsl_asrc_dma.c`.
- `fsl_asrc_m2m_init()`, `fsl_asrc_m2m_exit()`, `fsl_asrc_m2m_resume()`, and `fsl_asrc_m2m_suspend()` are declared for the core driver.

## Control Flow

`fsl_asrc.c` allocates and fills `struct fsl_asrc`, installs function pointers, and registers `fsl_asrc_component`. `fsl_asrc_dma.c` allocates `struct fsl_asrc_pair` per PCM substream and uses the callback hooks to request pairs, get FIFO addresses, and acquire DMA channels. `fsl_asrc_m2m.c` allocates pair contexts for compressed M2M streams, then calls the same hook table for pair setup, DMA operation, and suspend/resume coordination.

## Dependencies

The header assumes kernel DMAengine, IMX DMA data, ALSA PCM/compress, regmap, clocks, platform devices, completion, and spinlock types are available through including files. It is included by the ASRC core, PCM DMA, and M2M source files, so definitions here are part of an internal multi-file ABI.

## Integration Points

- The `pair_priv_size` field lets the core reserve hardware-specific pair-private storage when PCM DMA or M2M code allocates `struct fsl_asrc_pair`.
- Function pointers decouple generic DMA/M2M plumbing from ASRC register programming.
- `asrc->pair[]` is a shared registry used for resource ownership, IRQ error attribution, PCM shutdown cleanup, and M2M suspend/resume scans.
- `asrc->asrc_rate` and `asrc->asrc_format` are set by probe and consumed by DPCM PCM configuration.

## Risks

- `IN` and `OUT` are numeric indexes, not typed enums; accidental boolean or stream-direction confusion can swap source and destination behavior.
- Lifetime ownership of `struct fsl_asrc_pair` differs between PCM and M2M paths; all callbacks must tolerate pair contexts that have DMA buffers only in M2M mode.
- The callback table must be fully populated before registering components or M2M devices.
- `asrc->pair[]` is shared across IRQ, PCM, and M2M paths; changes to locking or direct writes need careful review.
- Adding fields to `struct fsl_asrc_pair` can affect allocations using `sizeof(*pair) + asrc->pair_priv_size`.

## Test and Build Signals

- Build should catch missing prototypes or incompatible callback signatures across all three ASRC implementation files.
- Runtime tests should include simultaneous pair allocation attempts, PCM open/close without full hw_params, M2M task create/free, and suspend/resume while M2M DMA completions are pending.
- Review signs of breakage include unresolved `fsl_asrc_component`, bad pair-private pointer arithmetic, swapped IN/OUT DMA channels, or stale pair entries after shutdown.
