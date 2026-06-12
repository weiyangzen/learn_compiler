# Research: sources/linux/drivers/dma/ti/k3-psil-am62a.c

## Purpose
This file defines the AM62A PSI-L endpoint map. It closely tracks AM62 but adds both transfer-mode and packet-mode PDMA helper macros and remaps the CSI2RX thread-ID range to the AM62A address space.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_ETHERNET`, `PSIL_SAUL`, `PSIL_PDMA_MCASP`, `PSIL_CSI2RX`.
- Static maps: `am62a_src_ep_map[]` and `am62a_dst_ep_map[]`.
- Exported map object: `struct psil_ep_map am62a_ep_map`.

## Control Flow
- Static initializers describe RX/source and TX/destination thread IDs for SAUL, SPI/UART PDMA, MCASP, CPSW3G, and CSI2RX.
- `am62a_ep_map` publishes array pointers and counts to the core PSI-L library.

## Dependencies
- Private PSI-L header and the shared lookup implementation in `k3-psil.c`.

## Integration Points
- Selected by `k3-psil.c` when the running SoC family string is `AM62AX`.
- Gives K3 DMA consumers the flow/channel mapping needed for AM62A Ethernet and accelerator endpoints while reusing the same lookup machinery as other K3 SoCs.

## Risks
- The file defines `PSIL_PDMA_XY_TR` but the current table content uses primarily packet-mode and native endpoints; future maintainers may assume transfer-mode coverage already exists and forget to add entries.
- The AM62A CSI2RX IDs differ from AM62, so accidentally reusing the wrong map would fail silently at lookup time rather than at build time.

## Test/Build Signals
- Build signal: `am62a_ep_map` is linked into the PSI-L library.
- Runtime signal: `psil_get_ep_config` should resolve AM62A CSI2RX IDs in the `0x5000` range rather than the AM62 `0x4700` range.

