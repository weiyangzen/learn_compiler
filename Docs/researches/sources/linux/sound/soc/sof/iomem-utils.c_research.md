# Research: sources/linux/sound/soc/sof/iomem-utils.c

## Purpose
This file provides non-inlined MMIO, mailbox, and firmware block memory helpers used by SOF DSP ops tables. It abstracts register and memory access through `snd_sof_dev` BAR mappings.

## Important APIs/data structures
Exported functions include `sof_io_write()`, `sof_io_read()`, `sof_io_write64()`, `sof_io_read64()`, `sof_mailbox_write()`, `sof_mailbox_read()`, `sof_block_write()`, and `sof_block_read()`. They operate on `struct snd_sof_dev`, mapped BAR pointers in `sdev->bar[]`, `sdev->mailbox_bar`, and firmware block types resolved by `snd_sof_dsp_get_bar_index()`.

## Control flow
Register helpers directly call `writel/readl` or `writeq/readq`. Mailbox helpers compute `sdev->bar[sdev->mailbox_bar] + offset` and copy to or from I/O memory. `sof_block_write()` maps firmware block type to BAR, writes aligned 32-bit words with `__iowrite32_copy`, then preserves unaffected bytes in a trailing partial word with read/modify/write. `sof_block_read()` copies from the mapped BAR.

## Dependencies
The file depends on Linux I/O accessors, non-atomic 64-bit I/O helpers, SOF private structures, and ops helpers. It assumes platform probe code has already mapped BARs and configured the mailbox BAR.

## Integration points
These helpers are referenced in platform `snd_sof_dsp_ops` tables for register IO, mailbox IO, firmware loading, and debug/data movement. IPC, loader, and topology flows rely on them indirectly through `snd_sof_dsp_*` wrappers.

## Risks
The helpers do not validate offsets against BAR sizes; callers must provide safe offsets and sizes. `sof_block_write()` reads a full trailing 32-bit word for partial writes, so the destination must tolerate that access. Unaligned source casting for the trailing word assumes the copied data buffer can be read as a `u32`.

## Test/build signals
Build success requires architecture support for the I/O helpers. Runtime signals include successful firmware block loading, mailbox IPC data movement, debugfs region reads, and absence of MMIO faults on partial-size writes.
