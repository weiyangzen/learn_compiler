# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_cfg_regs.h

## Purpose
This auto-generated header is the MMIO register map for the Gaudi `TPC2_CFG` block. It serves the same role as the TPC1 configuration header but for TPC instance 2, giving driver code symbolic access to tensor descriptors, kernel launch state, execution control, debug memory, LUT pointers, and MBIST controls. The register span in this file runs from `0xE86400` through `0xE86E3C`.

## Important APIs/Data Structures
The only API surface is the `mmTPC2_CFG_*` macro set.

- `KERNEL_TENSOR_<0..15>_*`: sixteen per-kernel tensor descriptor records with 64-bit base address split across low/high registers, padding, config, and five dimension size/stride pairs.
- `KERNEL_SYNC_OBJECT_*`, `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_<0..4>`, `KERNEL_TID_SIZE_DIM_<0..4>`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`, `KERNEL_SRF_<0..31>`: launch image and scalar-register programming.
- Core control/status families: `ROUND_CSR`, `PROT`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `LFSR_POLYNOM`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`.
- Memory- and transport-facing controls: `ICACHE_BASE_ADDERESS_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`, `ARUSER_*`, `AWUSER_*`.
- Data-table and diagnostics support: `LUT_FUNC{32,64,128,256}_BASE_ADDR_*`, `TSB_CFG_*`, `DBGMEM_*`, inflight counters, `IRQ_OCCOUPY_CNTR`, `FUNC_MBIST_*`.
- Mirrored queue-manager launch image: `QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_BASE_ADDRESS_*`, `QM_TID_*`, `QM_KERNEL_*`, `QM_SRF_<0..31>`.

## Control Flow
The header contains no executable code. The implied hardware programming sequence is:

1. Fill either the `KERNEL_*` or `QM_*` descriptor bank with tensor and launch metadata.
2. Program kernel instruction memory base, thread-domain bounds, and scalar registers.
3. Set auxiliary transport controls such as AXI user fields, cache base, LUT backing addresses, and rate limits.
4. Start or gate execution with `TPC_CMD` and `TPC_EXECUTE`, and inspect `STATUS`, interrupt state, and inflight counters for progress.
5. Use debug-memory or MBIST registers only in specialized validation, bring-up, or failure-analysis flows.

## Dependencies
This file is standalone at the C level and depends on external users for meaning. Real dependencies are HabanaLabs MMIO helpers and TPC dispatch code that knows how to populate the register image. The generated-file banner indicates the source of truth is external to this repository file.

## Integration Points
- TPC2 launch and scheduling code is the direct consumer of the `KERNEL_*` and `QM_*` register groups.
- Interrupt-service and health-monitoring paths integrate through `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, and `STATUS`.
- Memory tuning code integrates through rate-limit, instruction-cache, and AXI-user registers.
- Debug and manufacturing support integrate through `DBGMEM_*`, inflight counters, and `FUNC_MBIST_*`.
- Any multi-TPC orchestration layer must treat this file as TPC2-specific because all symbolic names and base offsets are instance-local.

## Risks
- The similarity to `TPC1_CFG` makes copy/paste mistakes between instances a concrete risk.
- Split-address programming and repeated multidimensional tensor records create many opportunities for off-by-one or partial-initialization bugs.
- Using `KERNEL_*` when the flow expects `QM_*`, or vice versa, would misconfigure execution without compiler help.
- The header exposes no field masks or comments, so consumers must rely on external knowledge for bit interpretation.
- Auto-generation means local documentation can become stale if the hardware description changes upstream.

## Test/Build Signals
- Strong build signal: valid include guard and pure macro content make compilation mechanically low risk.
- Strong structural signal: register naming and spacing are internally consistent and mirror a formal hardware schema.
- Weak behavioral signal: there are no tests, reset values, or semantic comments in the header itself.
- Useful validation would be successful driver builds plus runtime tests that configure TPC2 tensors, launch work, and confirm sane status/interrupt behavior.
