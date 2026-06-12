# Research: sources/linux/sound/isa/gus/gus_pcm.c

## Purpose

`gus_pcm.c` implements ALSA PCM playback and capture for the GF1 synth engine. Playback emulates autoinit DMA by copying periods into onboard DRAM and driving GF1 voices; capture uses GF1 record DMA for plain GF1 cards.

## Important APIs/Data Structures

- `struct gus_pcm_private` stores per-playback-substream state: GF1 card, substream, voices, allocated onboard memory, current block, DMA sizes, flags, waitqueue, and DMA completion count.
- `snd_gf1_pcm_new()` creates the ALSA PCM device and PCM playback-volume control.
- Playback ops include open/close, hw_params/free, prepare, trigger, pointer, copy, and silence callbacks.
- Capture ops include open/close, hw_params, prepare, trigger, and pointer callbacks.
- Hardware descriptors `snd_gf1_pcm_playback` and `snd_gf1_pcm_capture` describe supported formats, rates, channels, and buffer limits.

## Control Flow

Playback open allocates private state and initializes shared GF1 DMA use. `hw_params()` allocates GF1 onboard memory and GF1 voices. Copy/silence callbacks place data into the runtime DMA area and either queue a GF1 DMA transfer for larger chunks or poke small chunks directly. `prepare()` records buffer and period geometry. Start trigger programs GF1 voice address, frequency, pan, volume-ramp, and IRQ settings; wave interrupts advance block position, update end addresses for the next period, and call `snd_pcm_period_elapsed()`. Stop trigger clears active state and stops voices.

Capture is available only for non-InterWave, non-ESS, non-ACE cards. It programs record DMA for one period, restarts it on each DMA-read interrupt, advances `c_pos`, and reports elapsed periods.

## Dependencies

- Depends on GF1 DMA, memory allocator, voice allocation, register I/O, volume conversion, and interrupt callbacks from the shared GUS library.
- Uses ALSA PCM core, PCM constraints, managed DMA buffers, and control APIs.
- Includes `gus_tables.h` for volume/attenuation data used by conversion helpers.

## Integration Points

- Board drivers call `snd_gf1_pcm_new()` to add synth PCM devices, often alongside WSS or ES1688 codec PCM devices.
- Playback DMA queues through `gus_dma.c`; wave/volume interrupts are dispatched from `gus_irq.c`.
- Playback volume controls interact with active voices and GF1 volume registers.

## Risks

- The source contains a duplicated `if (cmd == SNDRV_PCM_TRIGGER_START)` line in capture trigger flow; any edit here should verify control-flow correctness carefully.
- Playback uses noninterleaved ALSA semantics and maps stereo voices into separate GF1 memory regions; position math must respect channel count and format width.
- DMA completion wait on close is bounded; missed callbacks produce a serious DMA error log.
- Period/block calculations assume valid ALSA constraints and can break if period bytes are not aligned to the expected GF1/DMA granularity.
- Capture reprograms DMA every period because GF1 capture lacks autoinit; interrupt timing regressions can lose samples.

## Test/Build Signals

- PCM playback should cover 8-bit/16-bit, signed/unsigned, mono/stereo, copy and silence paths.
- Capture tests should run on plain GF1-capable configuration and validate period interrupts and pointer advancement.
- Close after active playback should not time out waiting for `dma_count`.
- Mixer tests should verify PCM playback volume changes while voices are active.
