# Research: sources/linux/sound/isa/gus/gus_mem_proc.c

## Purpose

`gus_mem_proc.c` creates ALSA proc data entries that expose detected GF1/InterWave RAM and ROM banks for reading. It bridges proc reads to the DRAM/ROM read helper in `gus_dram.c`.

## Important APIs/Data Structures

- `struct gus_proc_private` stores whether the entry targets ROM, its address, size, and the owning `struct snd_gus_card`.
- `snd_gf1_mem_proc_init()` creates `gus-ram-N` and `gus-rom-N` entries for populated banks.
- `snd_gf1_mem_proc_dump()` services reads by calling `snd_gus_dram_read()`.
- `snd_gf1_mem_proc_free()` releases per-entry private data.

## Control Flow

During initialization, the function iterates the four RAM bank descriptors and creates a data proc entry for each non-empty bank. It then iterates ROM-present bits and creates ROM entries. Each entry stores bank metadata and uses `snd_gf1_mem_proc_ops` for reads. A read delegates to `snd_gus_dram_read()` and returns the requested byte count on success.

## Dependencies

- Depends on ALSA info/proc APIs and GF1 memory bank state in `struct snd_gus_card`.
- Uses `snd_gus_dram_read()` for hardware access.
- RAM bank sizes come from GUS or InterWave memory detection; ROM presence and size come from InterWave detection.

## Integration Points

- Called by shared GF1 initialization after memory detection and allocator setup.
- Provides user-visible diagnostics/dumps of onboard sample RAM or InterWave ROM.
- Entry cleanup is handled by ALSA proc private-free callbacks.

## Risks

- The stored `address` is not used by `snd_gf1_mem_proc_dump()`, which passes `pos` directly; this appears to assume entry-relative offsets but can ignore nonzero bank bases.
- Entry creation failure after allocating `priv` can leak if `snd_card_proc_new()` fails because the private-free hook is only installed on success.
- Reads trust proc `count`/`pos` against `entry->size`; correctness depends on ALSA info core bounds.
- ROM size is reused for each present ROM bank, which may not model asymmetric ROM layouts.

## Test/Build Signals

- Build `snd-gus-lib.o` and boot/probe InterWave hardware to get both RAM and ROM entries.
- Reading `gus-ram-*` or `gus-rom-*` should return data-sized streams and propagate DRAM read errors.
- Static review should cover the entry address handling if bank offsets are important.
