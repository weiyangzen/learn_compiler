# Research: sources/linux/sound/isa/sb/emu8000_patch.c

## Purpose
`emu8000_patch.c` implements SoundFont sample memory management and sample loading for EMU8000 DRAM. It converts user sample data into signed 16-bit words, writes it through EMU8000 sample-memory DMA registers, handles reverse/bidirectional loops and blank loops, and frees or resets sample allocations.

## Important APIs/Data Structures
The exported-to-local callbacks are `snd_emu8000_sample_new()`, `snd_emu8000_sample_free()`, and `snd_emu8000_sample_reset()`. It uses `struct snd_emux`, `struct snd_sf_sample`, `struct snd_util_memhdr`, and `struct snd_emu8000`. Constants define blank-loop layout, and module parameter `emu8000_reset_addr` controls whether sample-memory write address is reset for each word.

## Control Flow
Sample loading computes true size from sample length, loop mode, and blank-loop requirements, allocates DRAM memory from the util memory header, validates user access size, terminates all voices, opens EMU8000 DMA by locking DRAM voices, sets the write address, copies each word from user data with 8-bit/unsigned/endian conversion, inserts reverse loop data for bidirectional or reverse loops, appends blank loop data when requested, adjusts sample start/end/loop addresses by the EMU8000 DRAM offset, closes DMA, and reinitializes FM refresh. Freeing releases the util memory block; reset terminates all Emux voices.

## Dependencies
It depends on `emu8000_local.h`, user access helpers, scheduling/signal helpers, module parameters, Emux voice locking, util memory allocation, and low-level `snd_emu8000_dma_chan()` plus EMU8000 DMA registers.

## Integration Points
`emu8000_callback.c` installs these functions as `snd_emux_operators` sample callbacks. Generic SoundFont loaders call them when users upload or remove samples. The loaded sample addresses are later used by the voice programming callbacks.

## Risks
On allocation success followed by access validation failure, the current function returns without freeing the allocated block, so error cleanup needs scrutiny. User data conversion depends on mode flags matching actual payload layout. The address-reset module parameter trades speed for reliability around documented write-address glitches. Loading terminates all voices and locks many channels, which disrupts active playback.

## Test/Build Signals
Build signals come from `snd-emu8000-synth`. Runtime signals include successful SoundFont uploads, correct DRAM allocation accounting, looped samples playing without clicks at loop ends, and graceful failure for invalid user buffers or insufficient DRAM.
