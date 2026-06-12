# Research: sources/linux/arch/mips/mm/sc-ip22.c

## Purpose
Implements Indy/IP22 secondary-cache control for R4600/R5000-era SGI systems. It handles cache wipe, DMA-oriented invalidate/writeback, enable/disable sequencing, and EEPROM-based cache-size probing.

## Important APIs/data structures
- `indy_sc_wipe()` is inline assembly that iterates secondary-cache lines through a 64-bit uncached alias.
- `indy_sc_wback_invalidate()` maps an address range to cache indices and wipes one or two wrapped segments.
- `indy_sc_enable()` and `indy_sc_disable()` manipulate CP0 status and controller-visible addresses to toggle the cache.
- `indy_sc_probe()` reads EEPROM byte 17 via `ip22_eeprom_read()` and stores `scache_size`.
- `indy_sc_ops` publishes `bcache_ops`, and `indy_sc_init()` installs it into `bcops`.

## Control flow
Initialization probes the cache size from platform EEPROM, prints the discovered geometry, enables the cache, and registers the operations table. DMA invalidation computes index ranges from the requested physical span, disables interrupts, then wipes either a single linear index interval or two wraparound intervals.

## Dependencies
Tied to SGI IP22 platform headers and memory-controller helpers in `asm/sgi/ip22.h` and `asm/sgi/mc.h`. It also relies on the generic MIPS bcache abstraction and low-level CP0/cache semantics.

## Integration points
This file is a platform-specific `bcops` provider. Higher-level DMA and cache-maintenance paths call through `bcops` without needing to know the IP22-specific assembly or EEPROM format.

## Risks
The code is highly hardware-specific and uses hand-written 64-bit assembly inside a 32-bit environment. Incorrect status-register manipulation or wrong cache geometry would damage coherency globally, and comments note uncertainty around invalidate-vs-writeback semantics.

## Test/build signals
`printk()` probe output and `indy_sc_init()` are the main runtime signals. Effective coverage comes from booting an IP22-class system and exercising DMA or cache-flush paths.
