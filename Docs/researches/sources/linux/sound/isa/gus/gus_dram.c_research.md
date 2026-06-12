# Research: sources/linux/sound/isa/gus/gus_dram.c

## Purpose

`gus_dram.c` provides user-buffer read and write helpers for GF1/InterWave onboard DRAM and ROM. It is the low-level data mover used by proc memory dumps and exported DRAM access APIs.

## Important APIs/Data Structures

- `snd_gus_dram_write()` copies user data into GF1 RAM.
- `snd_gus_dram_read()` copies GF1 RAM or InterWave ROM data back to user space.
- Internal `snd_gus_dram_poke()` and `snd_gus_dram_peek()` process data in 256-byte stack buffers.
- The `rom` argument in read selects InterWave ROM mode versus RAM mode.

## Control Flow

Writes loop until `size` bytes have been copied from the user buffer. For InterWave cards, the function selects DRAM I/O cycles, programs the DRAM address once per chunk, and writes with `outsb()`. For non-InterWave GF1 cards, it writes each byte through `snd_gf1_poke()`.

Reads mirror that flow. InterWave reads select ROM or RAM via `SNDRV_GF1_GB_MEMORY_CONTROL`, set the address, read a chunk with `insb()`, restore RAM selection, and copy the chunk to user space. Non-InterWave reads use byte-by-byte `snd_gf1_peek()`.

## Dependencies

- Uses user-copy helpers, GF1 register helpers, and `struct snd_gus_card` from `<sound/gus.h>`.
- Depends on `reg_lock` when using InterWave burst I/O and on `snd_gf1_poke()`/`snd_gf1_peek()` locking for plain GF1.
- Called by `gus_mem_proc.c` and exported through `gus_main.c`.

## Integration Points

- Proc entries for `gus-ram-*` and `gus-rom-*` use `snd_gus_dram_read()` to expose memory contents.
- Synth or diagnostic code can use the exported read/write APIs for sample or patch memory transfer.
- InterWave memory detection also relies on the same GF1 address and memory-control conventions.

## Risks

- The helper does not validate address/size against detected memory banks; callers must pass safe ranges.
- User-copy faults return `-EFAULT` after partial hardware transfer may already have occurred.
- InterWave memory-control state is temporarily changed and must be restored correctly to RAM mode.
- Byte-by-byte fallback is slow and timing-sensitive but required for plain GF1 access.

## Test/Build Signals

- Build through `snd-gus-lib.o`.
- Proc memory reads should return expected byte counts and user-copy failures should propagate as errors.
- InterWave ROM reads should switch memory-control mode without disturbing subsequent RAM access.
- Boundary testing should be done by callers because this file does not enforce bank limits.
