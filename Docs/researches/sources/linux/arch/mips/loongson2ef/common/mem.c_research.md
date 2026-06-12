# Research: sources/linux/arch/mips/loongson2ef/common/mem.c

## Purpose
- Declares available RAM to memblock and optionally programs CPU address windows for DDR access on Loongson 2E/2F systems.

## Important APIs/Data Structures
- Global `memsize` and `highmemsize` back the memory sizing performed by `prom_init_memory()`.
- `prom_init_memory()` calls `memblock_add()` for low memory, conditionally configures `ADDRWIN_WIN3`, and on 64-bit builds adds high memory at `LOONGSON_HIGHMEM_START`.

## Control Flow
- The function first registers low RAM, then computes a window-size bit field for address-window hardware, and finally exposes highmem if present.

## Dependencies
- Uses memblock APIs, address-window macros from `loongson.h`, and the environment values initialized in `env.c`.

## Integration Points
- Invoked from `common/init.c`; its memory map underpins later paging, DMA, and PCI memory assumptions.

## Risks
- An incorrect size-to-window calculation can alias DDR mappings, and bad `memsize` values would corrupt the system memory map immediately.

## Test/Build Signals
- Healthy signals are correct RAM totals in boot logs and the absence of early page allocator or memory aliasing failures.
