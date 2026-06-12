# Research: sources/linux/drivers/misc/cb710/sgbuf2.c

## Purpose
This file provides CB710 scatterlist helper functions for reading and writing 32-bit words from `sg_mapping_iter` buffers while handling segment boundaries, short tails, and unaligned addresses.

## Important APIs/data structures
The exported APIs are `cb710_sg_dwiter_read_next_block()` and `cb710_sg_dwiter_write_next_block()`. The main data structure is `struct sg_mapping_iter`, whose `addr`, `length`, and `consumed` fields are advanced by the helpers.

Local helpers include `sg_dwiter_next()`, `sg_dwiter_is_at_end()`, `sg_dwiter_read_buffer()`, `needs_unaligned_copy()`, `sg_dwiter_get_next_block()`, and `sg_dwiter_write_slow()`.

## Control flow
The fast path calls `sg_dwiter_get_next_block()`, which returns a direct 32-bit pointer when at least four bytes are available and the pointer is suitably aligned or the architecture supports efficient unaligned access. If the iterator is exhausted, reads return zero and writes discard data.

The slow read path copies bytes across segment boundaries into a local 32-bit word and pads missing tail bytes with zero. The slow write path copies only bytes available in mapped segments and discards bytes past the buffer end.

## Dependencies
The file depends on Linux kernel, module, scatterlist mapping iterator APIs, architecture unaligned-access configuration, and `linux/cb710.h` for exported declarations.

## Integration points
The helpers are linked into the CB710 core object and exported to CB710 child/card-format drivers that need dword-oriented FIFO or DMA buffer access over scatterlists.

## Risks
`sg_dwiter_write_slow()` copies to `miter->addr` rather than `miter->addr + miter->consumed`, which is notable when reasoning about partial writes. Any misuse of `sg_mapping_iter` lifecycle outside this file can corrupt mappings. Endianness is not converted; callers must interpret the 32-bit word in host order.

## Test/build signals
Build signals are GPL exports for both helper functions. Runtime validation requires scatterlist reads/writes across aligned segments, unaligned offsets, segment boundaries, and short final tails.
