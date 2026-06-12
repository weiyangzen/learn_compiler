# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_regs.h

## Purpose
This header maps the full `DCORE0_EDMA0_QM` queue-manager register bank for EDMA0 in DCORE0.

## Important APIs/data structures
- Global control and error capture: `mmDCORE0_EDMA0_QM_GLBL_*`, `GLBL_ERR_*`, `GLBL_PROT`.
- Producer/completion queue banks: `PQ_*`, `CQ_*`, `CQ_IFIFO_*`.
- Command processor banks: `CP_MSG_BASE*`, `CP_FENCE*`, `CP_*`.
- PQC, arbitration, and master-credit banks: `PQC_*`, `ARB_*`.
- ARC completion queue and ARC-facing message registers: `ARC_CQ_*`, `CP_WR_ARC_ADDR_*`, `*_MSG_BASE_*`.
- Address and range helpers: `ADDR_OVRD`, `ENGINE_BASE_ADDR_*`, `QM_BASE_ADDR_*`, `LOCAL_RANGE_*`.
- Error/status/perf: `SEI_STATUS`, `SEI_MASK`, `GLBL_ERR_ADDR_*`, `IND_GW_APB_*`, `PERF_CNT_*`.
- Address span: `0x41CA000` through `0x41CAD70`, 517 registers.

## Control flow
The register layout implies a layered queue-manager flow:
1. Configure global behavior and queue ownership.
2. Set up producer/completion queues and command-processor message storage.
3. Tune arbitration and credits for the many masters/slaves represented in the bank.
4. Run traffic and inspect error, SEI, indirect-gateway, and perf state.

## Dependencies
- Field encodings are in `dcore0_edma0_qm_masks.h`.
- ARC control companion bank is `dcore0_edma0_qm_arc_aux_regs.h`.
- Non-secure AXUSER bank is `dcore0_edma0_qm_axuser_nonsecured_regs.h`.
- CGM state is in `dcore0_edma0_qm_cgm_regs.h`.

## Integration points
- Queue-manager initialization for EDMA0 work submission.
- Command-processor and ARC-firmware coordination.
- Arbitration/performance analysis and indirect APB access tooling.

## Risks
- The bank is too large for ad hoc access patterns; maintainability depends on higher-level wrappers for PQ, CQ, CP, and ARB sub-blocks.
- Misindexing one queue among many can produce valid-looking but wrong behavior.
- Several sub-blocks here are recovery-critical, so reset flows must know which state is persistent or reconstructable.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: queue bring-up, fence completion, arbitration fairness, and accurate performance/error telemetry.
