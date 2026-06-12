# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/chan506f.c

## Purpose
Implements NV50-class GPFIFO channel operations for class 506F-style hardware.

## Important APIs/data structures
Exports `nvif_chan506f_ctor()`, `nvif_chan506f_gpfifo_kick()`, and `nvif_chan506f_gpfifo_push()`. Static helpers read userd GET pointers and populate a `nvif_chan_func` table.

## Control flow
GPFIFO push writes low/high address and control words to the mapped GPFIFO ring, advances `cur`, and reduces `free`. Kick writes the PUT pointer to userd after a write memory barrier. Push GET reading uses TOP_LEVEL_GET registers and updates cached hardware GET when valid.

## Dependencies
Depends on generic `nvif_chan_gpfifo_ctor()`, NVIF MMIO accessors, userd register layout at offsets `0x58`, `0x5c`, `0x88`, and `0x8c`, and class 506F packet format.

## Integration points
Used directly for 506F channels and as shared push/kick helpers by later channel implementations.

## Risks
Register offsets and bit packing are hardware contracts. Missing the memory barrier before PUT can expose stale GPFIFO entries. Free count underflow is guarded only by `WARN_ON`.

## Test/build signals
Submit push buffers with and without prefetch, force GPFIFO wraparound, and verify GET/PUT progress. Build depends on `nvif/chan.h`.
