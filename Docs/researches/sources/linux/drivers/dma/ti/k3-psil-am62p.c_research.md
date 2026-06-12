# Research: sources/linux/drivers/dma/ti/k3-psil-am62p.c

## Purpose
This file defines the AM62P/J722S PSI-L endpoint map. It extends the AM62A-style map with a much larger CSI2RX source-thread inventory and is also reused for the `J722S` family in the core SoC lookup table.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_ETHERNET`, `PSIL_SAUL`, `PSIL_PDMA_MCASP`, `PSIL_CSI2RX`.
- Static maps: `am62p_src_ep_map[]` and `am62p_dst_ep_map[]`.
- Exported map object: `struct psil_ep_map am62p_ep_map`.

## Control Flow
- Static initialization covers SAUL, SPI/UART PDMA, MCASP, CPSW3G, and multiple CSI receiver banks for RX/source threads plus matching TX/destination entries for SAUL, PDMA, MCASP, and Ethernet.
- `am62p_ep_map` publishes the arrays and counts to the shared PSI-L lookup code.

## Dependencies
- `k3-psil-priv.h` and the core `k3-psil.c` selector/lookup logic.

## Integration Points
- Selected for both `AM62PX` and `J722S` families by the SoC table in `k3-psil.c`.
- Encodes additional CSI2RX thread ranges (`0x5100`..`0x531f`) noted as J722S-only in comments, so one map intentionally spans two closely related SoCs.

## Risks
- The source map contains duplicated `0x5000`..`0x501f` CSI2RX entries before the J722S-only ranges; if intentional it should rely on first-match semantics, and if accidental it introduces redundant data that could hide maintenance mistakes.
- Sharing one map between AM62P and J722S makes the file sensitive to any divergence between those SoCs; adding J722S-only threads here can overdescribe AM62P capabilities.
- As with other PSI-L maps, errors in thread IDs or flow metadata will only surface through failed runtime DMA integration.

## Test/Build Signals
- Build signal: successful inclusion of `am62p_ep_map` in `k3-psil-lib.o`.
- Runtime signal: lookups for `AM62PX` or `J722S` should both resolve against this map, including the extended CSI2RX ranges.

