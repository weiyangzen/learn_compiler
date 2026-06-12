# Research: sources/linux/drivers/acpi/arm64/dma.c

## Purpose
This file implements arm64 ACPI DMA setup policy for devices, combining generic ACPI DMA ranges and IORT-derived addressing limits to configure masks and bus DMA limits.

## Important APIs/data structures
- `acpi_arch_dma_setup(struct device *dev)` is the only API in the file.
- It consumes `dev->dma_mask`, `dev->coherent_dma_mask`, `dev->dma_range_map`, and `dev->bus_dma_limit`.

## Control flow
- The function first ensures `dev->dma_mask` exists, warning and coercing it to the coherent mask pointer if necessary.
- It computes an initial address limit from the coherent mask, exits early if `dma_range_map` is already set, and then tries `acpi_dma_get_range()`.
- If generic ACPI DMA ranges are absent (`-ENODEV`), it falls back to `iort_dma_get_ranges()`.
- On success, it clamps both DMA masks and records the resulting bus limit.

## Dependencies
- Depends on generic ACPI DMA helpers, the arm64 IORT runtime API, and direct-DMA helpers.

## Integration points
- Serves as the architecture hook used when ACPI-created devices need DMA configuration.
- Works with `iort.c` to extend coverage to devices whose DMA constraints are described only in IORT.

## Risks
- A missing DMA mask is tolerated but flagged because it indicates bus code did not initialize the device correctly.
- If firmware provides bad limits, the function can over-constrain or under-constrain DMA masks.

## Test/build signals
- There is no standalone init path; success is reflected in correctly initialized device DMA masks and optional debug messages like `dma_range_map already set`.
