# Research: sources/linux/drivers/dma/ti/k3-psil-j7200.c

## Purpose
This file defines the J7200 PSI-L endpoint map, covering audio PDMA, SPI/USART PDMA groups, CPSW5/CPSW0 Ethernet, MCU peripherals, ADC, and SA2UL accelerator endpoints.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_PDMA_MCASP`, `PSIL_ETHERNET`, `PSIL_SA2UL`.
- Static maps: `j7200_src_ep_map[]` and `j7200_dst_ep_map[]`.
- Exported object: `struct psil_ep_map j7200_ep_map`.

## Control Flow
- The file is entirely static initialization, separating RX/source and TX/destination thread ranges.
- `j7200_ep_map` provides array pointers and counts for the core PSI-L lookup layer.

## Dependencies
- Private PSI-L header and core `k3-psil.c`.

## Integration Points
- Selected by `k3-psil.c` for SoC family `J7200`.
- Supplies thread metadata for both main-domain and MCU-domain peripherals, allowing one runtime library to satisfy diverse DMA clients.

## Risks
- Large grouped ranges such as SPI and USART are expressed as many literal entries; maintenance drift is possible if SoC documentation changes.
- CPSW5 and CPSW0 both appear with native Ethernet endpoints, so callers rely on thread IDs alone to distinguish domains.

## Test/Build Signals
- Build signal: exported `j7200_ep_map` in the PSI-L composite object.
- Runtime signal: successful lookup of J7200 main-domain and MCU-domain thread IDs after SoC selection.

