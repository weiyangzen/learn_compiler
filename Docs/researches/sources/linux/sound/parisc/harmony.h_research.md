# Research: sources/linux/sound/parisc/harmony.h

## Purpose

`harmony.h` is the private hardware definition header for the PA-RISC Harmony ALSA driver. It defines the driver state structure, DMA buffer metadata, hardware register offsets, control/status bitfields, gain layout, supported sample-rate encodings, and buffer sizing constants used by `harmony.c`.

## Important APIs and Data Structures

- `struct harmony_buffer` tracks a DMA base address, current buffer offset, period count, total size, and coherence flag.
- `struct snd_harmony` is the driver-private device state: IRQ, physical and remapped I/O addresses, `parisc_device`, cached control state, DMA buffers, interrupt counters, ALSA card/PCM/substream/proc pointers, and spinlocks.
- Register offsets include `HARMONY_CNTL`, `HARMONY_GAINCTL`, playback/capture next/current address registers, `HARMONY_DSTATUS`, and reset/diagnostic registers.
- Control bits describe command pending, stereo, fixed rate encodings, interrupt enable/status, data format, mono/stereo selection, and gain fields.
- Buffer constants fix period size at `PAGE_SIZE`, with up to 16 periods for playback and capture plus one-page silence and graveyard buffers.

## Control Flow

The header itself has no executable flow. `harmony.c` uses these definitions to map ALSA runtime parameters into `h->st.rate`, `h->st.format`, and `h->st.stereo`, write hardware control registers, rotate DMA next-address registers in interrupts, and manipulate gain controls from mixer callbacks.

## Dependencies

The header assumes Linux kernel types such as `u32`, ALSA DMA/PCM/card structures, spinlocks, and PA-RISC device structures are already visible from including code. Register definitions are specific to the Harmony audio block on PA-RISC GSC/Lasi systems.

## Integration Points

`harmony.c` includes this header directly and uses almost every group of constants. The buffer and state structures are the shared contract between PCM open/prepare/trigger/pointer callbacks, interrupt handling, mixer controls, and device lifetime management.

## Risks

Register offsets and bit masks must match hardware exactly; incorrect values can hang the audio block or corrupt DMA. Fixed `PAGE_SIZE` periods constrain ALSA hardware capabilities and must remain aligned with the driver's interrupt programming model. The state structure carries both playback and capture state, but the implementation permits only one active direction at a time, so changes to duplex behavior would need careful updates here and in `harmony.c`.

## Test/Build Signals

Build signals include successful compilation of `harmony.c` with these private types and constants. Runtime signals include correct hardware reset/control writes, valid period rotation within `MAX_BUF_SIZE`, gain controls manipulating the expected bitfields, and interrupt counters reflecting playback, capture, silence, or graveyard paths.
