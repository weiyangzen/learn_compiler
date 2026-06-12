# Research: sources/linux/sound/soc/renesas/siu_pcm.c

## Purpose
This file implements the PCM component operations and DMA scheduling for the Renesas SuperH SIU driver. It handles ALSA open/close/prepare/trigger/pointer/new/free callbacks and drives playback/capture DMA one period at a time.

## Important APIs/data structures
Global `siu_ports[SIU_PORT_NUM]` holds allocated per-port state. `RWF_STM_RD` and `RWF_STM_WT` identify active read/write streams in `struct siu_stream::rw_flg`. `siu_component` is the exported `snd_soc_component_driver`. Helper macros compute maximum periods and period DMA offsets. The DMA filter fills `chan->private` from `struct sh_dmae_slave`.

## Control flow
`siu_pcm_new()` selects the SIU port from platform device ID, allocates the port via `siu_init_port()`, sets the managed DMA buffer, and initializes high-priority work items. `open()` chooses the DMA slave ID from platform data and requests a DMA channel. `prepare()` records buffer and period sizes, validates period divisibility, and computes frames per period. `trigger(START)` sets stream flags and queues work; the work function prepares a one-entry scatterlist for the current period, submits a DMAEngine slave SG transfer, enables the relevant FIFO bits, and starts DMA. The DMA callback advances `cur_period`, requeues work, and calls `snd_pcm_period_elapsed()`. `trigger(STOP)` disables FIFO bits and clears the active flag.

## Dependencies
This file depends on DMAEngine, SuperH DMAEngine slave metadata, ALSA PCM/component APIs, workqueues, and the SIU register/state definitions in `siu.h`. It expects platform data of type `struct siu_platform` to provide DMA slave IDs for port A and B.

## Integration points
`siu_component` is registered by `siu_dai.c`, while this file uses `siu_i2s_data` and `siu_port_info()` from the shared SIU layer. FIFO enable masks are derived from `port_info->stfifo`, which is populated by the DAI/SPB firmware setup. ALSA period reporting is tied to DMA completion callbacks.

## Risks
DMA is scheduled through a workqueue rather than pre-built cyclic descriptors, so callback/work latency can affect underrun/overrun behavior. Pointer reporting has period-level granularity only. The code assumes buffer size is an exact multiple of period size and rejects otherwise. Global `siu_ports` and `siu_i2s_data` make multi-device use unsafe. Capture uses the same completion callback name as playback, which is harmless but easy to misread.

## Test/build signals
Build requires `CONFIG_DMA_ENGINE`, SuperH DMAEngine support, and ASoC component APIs. Runtime health is visible through successful DMA channel allocation, valid platform DMA slave IDs, stable period callbacks, and no `buffer not multiple of period`, `DMA channel allocation failed`, or DMA descriptor submission errors.
