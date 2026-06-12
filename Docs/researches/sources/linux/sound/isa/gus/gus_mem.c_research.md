# Research: sources/linux/sound/isa/gus/gus_mem.c

## Purpose

`gus_mem.c` implements the allocator for GF1/InterWave onboard sample memory. It tracks allocated RAM blocks, supports 8-bit and 16-bit bank constraints, optional shared block IDs, debug reporting, and allocator setup/teardown.

## Important APIs/Data Structures

- `struct snd_gf1_mem` holds bank descriptors, a doubly linked block list, and `memory_mutex`.
- `struct snd_gf1_mem_block` records owner, address, size, 16-bit flag, sharing state, share ID, name, and list links.
- Public APIs are `snd_gf1_mem_alloc()`, `snd_gf1_mem_free()`, `snd_gf1_mem_xfree()`, `snd_gf1_mem_init()`, and `snd_gf1_mem_done()`.
- Internal search helpers include `snd_gf1_mem_find()`, `snd_gf1_mem_look()`, `snd_gf1_mem_share()`, and `snd_gf1_mem_xalloc()`.

## Control Flow

Initialization sets up the allocator mutex and reserves hardware-required blocks such as InterWave LFO memory and the default voice null sample. Allocation first checks for a matching share ID; if found with a matching size, it increments the share count. Otherwise it searches the appropriate 8-bit or 16-bit bank list for an aligned gap, creates a named block, and inserts it sorted by address.

Freeing looks up a block by address, decrements share references if present, or unlinks and releases the block. Debug builds add a read-only `gusmem` proc report that prints bank maps and allocated blocks.

## Dependencies

- Uses bank sizes populated by `gus_main.c` plain GF1 memory detection or `interwave.c` InterWave detection.
- Uses kernel allocation/string helpers and ALSA info support under `CONFIG_SND_DEBUG`.
- Called by PCM playback and external synth/sample users through exported APIs.

## Integration Points

- `gus_pcm.c` allocates "GF1 PCM" memory for playback buffers.
- Synth modules can allocate shared sample memory by share ID.
- `snd_gf1_mem_proc_init()` and debug `gusmem` output expose allocator state to users.

## Risks

- Gap search assumes the block list is sorted and bank descriptors are valid; corrupt bank data can produce invalid addresses.
- Shared allocation currently returns `NULL` after incrementing an existing share count, which is a subtle API behavior callers must understand.
- Alignment and 16-bit bank rules are hardware constraints; relaxing them can break DMA/sample playback.
- `snd_gf1_mem_xfree()` manipulates both sides of the list and is sensitive to first/last edge cases.

## Test/Build Signals

- Build with and without `CONFIG_SND_DEBUG`.
- PCM playback allocation/free should leave no leaked blocks after stream close.
- Allocation tests should cover alignment, 16-bit requests, out-of-memory paths, and shared-ID behavior.
- Debug `gusmem` output should show reserved blocks and changing usage during PCM/synth activity.
