# Research: sources/linux/drivers/net/wireless/ath/wil6210/pmc.c

## Purpose

`pmc.c` implements packet memory capture support for wil6210. It allocates DMA-backed descriptor and data buffers, commands firmware to write capture data, exposes capture data through debugfs reads, and releases capture resources.

## Important APIs and Data Structures

- `struct desc_alloc_info` tracks descriptor allocation metadata during setup.
- `wil_pmc_init()` initializes the PMC context.
- `wil_pmc_alloc()` allocates descriptor rings, data SKBs/pages, DMA mappings, and starts PMC capture through WMI.
- `wil_pmc_free()` stops capture if requested and frees all PMC allocations.
- `wil_pmc_last_cmd_status()` reports the last PMC command status.
- `wil_pmc_read()` and `wil_pmc_llseek()` expose captured data as a seekable debugfs binary stream.
- `wil_pmcring_read()` emits a textual descriptor-ring view through seq_file.

## Control Flow

Allocation validates descriptor count and size, rejects double allocation, allocates bookkeeping arrays, allocates the descriptor ring and per-descriptor data buffers, fills descriptor metadata including invalid sentinel values, maps DMA buffers, and sends firmware a PMC allocation/start command. Free optionally sends a stop/free command, then unmaps and releases descriptor/data buffers and resets context state. Reads translate file offsets into descriptor/data positions and copy captured bytes to userspace while respecting the allocated capture size.

## Dependencies

The file depends on Linux DMA allocation/mapping, SKB allocation, seq_file, file read/seek APIs, WMI PMC commands, `wil6210_priv` PMC context fields, and TX/RX descriptor definitions for buffer sizing and ring reporting.

## Integration Points

`debugfs.c` exposes PMC control and data files: `pmccfg` drives allocation/free, `pmcdata` reads the binary stream, and `pmcring` uses `wil_pmcring_read()`. Reset/remove paths call `wil_pmc_free()` through debugfs removal to ensure DMA resources are not left active.

## Risks

PMC allocates hardware-visible DMA resources, so partial allocation failures must unwind every mapped buffer. Descriptor counts and sizes come from debugfs input and need strict validation to avoid excessive memory use. Reading while capture is active can expose partially written buffers. Firmware command failure and local allocation state must stay synchronized to avoid firmware writing into freed memory.

## Test and Build Signals

Build signals include DMA and WMI PMC symbols. Runtime tests should allocate/free PMC through debugfs, verify invalid arguments fail, read `pmcdata` and `pmcring`, exercise allocation failure cleanup where possible, and remove the PCI device with PMC allocated to confirm resources are freed.
