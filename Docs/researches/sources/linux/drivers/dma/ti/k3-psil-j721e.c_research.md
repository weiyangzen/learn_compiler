# Research: sources/linux/drivers/dma/ti/k3-psil-j721e.c

## Purpose
This file defines the J721E PSI-L endpoint map. It is a large static catalog for SA2UL, PRU ICSSG, multiple McASP and miscellaneous PDMA groups, CSI2RX, CPSW9/CPSW0, and MCU-domain peripherals.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_PDMA_MCASP`, `PSIL_ETHERNET`, `PSIL_SA2UL`, `PSIL_CSI2RX`.
- Static maps: `j721e_src_ep_map[]` and `j721e_dst_ep_map[]`.
- Exported map object: `struct psil_ep_map j721e_ep_map`.

## Control Flow
- Static source entries enumerate RX-side threads for accelerator, Ethernet, PDMA audio/SPI/UART groups, CSI2RX, CPSW, and MCU peripherals.
- Static destination entries enumerate TX-side threads for the corresponding egress-capable domains.
- `j721e_ep_map` exposes both arrays to the generic runtime selector.

## Dependencies
- `k3-psil-priv.h` and the `J721E` family entry in `k3-psil.c`.

## Integration Points
- Supplies endpoint metadata used by K3 UDMA on J721E platforms, including the large CSI2RX range that later SoCs also resemble.
- Encodes multiple PDMA group namespaces (`PDMA6`..`PDMA15`, MCU PDMAs), making it the key translation layer between thread IDs and endpoint semantics.

## Risks
- The map is large enough that omissions or duplicate thread IDs are easy to miss in review.
- Several PDMA groups have sparse numbering (`0x460c`, `0x4618`, `0x4624`, `0x4630`, `0x463a`), so edits require careful alignment with hardware manuals.
- CSI2RX coverage is extensive; truncation or off-by-one mistakes would only appear under camera DMA use.

## Test/Build Signals
- Build signal: successful linkage of `j721e_ep_map`.
- Runtime signal: `psil_get_ep_config` resolves thread IDs across all listed PDMA, Ethernet, and CSI2RX ranges once the `J721E` family match is selected.

