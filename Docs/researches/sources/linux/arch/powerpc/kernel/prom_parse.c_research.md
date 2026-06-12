# Research: sources/linux/arch/powerpc/kernel/prom_parse.c

## Purpose
`prom_parse.c` provides a focused Open Firmware property parser for DMA windows. It converts firmware cell arrays into native numeric bus number, physical address, and size values.

## Important APIs/Data Structures
- `of_parse_dma_window(struct device_node *dn, const __be32 *dma_window, unsigned long *busno, unsigned long *phys, unsigned long *size)`: the only exported routine in the file.
- Uses OF helpers `of_get_property()`, `of_read_number()`, `of_n_addr_cells()`, and `of_n_size_cells()`.

## Control Flow
- Reads the first cell of `dma_window` as the bus number.
- Determines address-cell width from `ibm,#dma-address-cells`, then `#address-cells`, then the default OF node accessor.
- Parses the physical address using that cell width.
- Determines size-cell width from `ibm,#dma-size-cells` or `of_n_size_cells()`.
- Parses the size field and returns the three decoded values to the caller.

## Dependencies
- Depends on OF tree property conventions and big-endian cell encoding.
- Includes only generic kernel and OF parsing headers plus `asm/prom.h`.

## Integration Points
- Intended for PowerPC OF consumers that need to interpret DMA window properties on device nodes.
- Its fallback chain lets platform firmware override generic address/size cell counts with IBM-specific DMA-specific properties.

## Risks
- Incorrect property cell counts will shift parsing boundaries and produce wrong address or size values.
- The helper assumes the caller provides a correctly sized `dma_window` buffer; there is no local bounds validation.

## Test/Build Signals
- Extremely small surface area; the main build signal is successful linkage against OF helpers.
- Behavior is easy to reason about because it contains no platform conditionals, no hidden state, and no write-side effects.
