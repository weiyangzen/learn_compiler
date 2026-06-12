# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_reg_addr.h

## Purpose
`qed_reg_addr.h` is the QED hardware register address map. It provides symbolic register offsets and bitfield masks used by the driver to program parser, doorbell, queue manager, NIG/PTP, debug, DMA, context, MCP, and other hardware blocks.

## Important APIs/Data Structures
- The file is macro-only and defines no functions or structs.
- Early macros include CDU context/TID parameter masks and shifts, BAR0 storm RAM bases, parser search registers, TM/IGU/QM/DORQ control registers, MCP scratch addresses, and chip identity registers.
- Large middle sections define debug bus select/enable/shift/force registers across many hardware blocks.
- Late macros include RoCE, DPM, PTP, EDPM, GFT, and LLH filter registers such as `PRS_REG_SEARCH_ROCE`, `DORQ_REG_PF_DPM_ENABLE`, `NIG_REG_RX_PTP_EN`, `NIG_REG_TX_LLH_PTP_BUF_TS_MSB`, and `PRS_REG_GFT_CAM`.

## Control Flow
There is no runtime control flow. The header is consumed by code that passes these constants to `qed_rd()`, `qed_wr()`, `REG_WR16()`, and related register access helpers.

## Dependencies
The header is self-contained except for the C preprocessor. Consumers depend on its constants matching the hardware generation and firmware expectations.

## Integration Points
Files in this work item use it directly: `qed_ptp.c` programs NIG PTP/time-generator registers, `qed_rdma.c` programs parser and DPM registers, `qed_roce.c` programs RoCE parser/light-L2 registers, `qed_nvmetcp.c` includes it for storage-offload register context, and `qed_mng_tlv.c` uses shared-memory register addressing through related MCP macros.

## Risks
Incorrect register constants or bit masks can cause hardware misconfiguration that is hard to diagnose at compile time. Some names are chip-specific with BB/K2/AH variants, so consumers must select the correct register for the device family. Since this file is macro-only, there is no type checking for register block compatibility.

## Test/Build Signals
Build success validates only macro syntax and references. Real validation requires hardware or register-access simulation: PTP timestamping, RoCE parser enablement, RDMA DPM configuration, debug dumps, and MCP/shared-memory flows should exercise representative address groups.
