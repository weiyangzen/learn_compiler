# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_cfg_regs.h

## Purpose
This auto-generated header exposes the MMIO register offsets for the Gaudi `TPC3_CFG` block. It is the instance-3 variant of the TPC configuration map and is intended for driver code that sets up tensor descriptors, kernel launch metadata, control/status state, memory-system attributes, debug hooks, and MBIST support for TPC3. The register span in this file runs from `0xEC6400` through `0xEC6E3C`.

## Important APIs/Data Structures
The file consists entirely of `mmTPC3_CFG_*` macro definitions.

- `KERNEL_TENSOR_<0..15>_*`: sixteen kernel-facing tensor records, each carrying low/high base address, padding, config, and five dimension size/stride pairs.
- `KERNEL_SYNC_OBJECT_*`, `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_<0..4>`, `KERNEL_TID_SIZE_DIM_<0..4>`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`, `KERNEL_SRF_<0..31>`: core launch image and scalar-parameter programming.
- Global/core registers: `ROUND_CSR`, `PROT`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `LFSR_POLYNOM`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`.
- Transport and memory tuning: `ICACHE_BASE_ADDERESS_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`, `ARUSER_*`, `AWUSER_*`.
- Side data and diagnostics: `LUT_FUNC{32,64,128,256}_BASE_ADDR_*`, `TSB_CFG_*`, `DBGMEM_*`, inflight counters, `IRQ_OCCOUPY_CNTR`, `FUNC_MBIST_*`.
- Queue-manager mirror image: `QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_BASE_ADDRESS_*`, `QM_TID_*`, `QM_KERNEL_*`, `QM_SRF_<0..31>`.

## Control Flow
The header has no executable statements. Its register arrangement implies this configuration flow:

1. Program tensor descriptors for one of the two descriptor banks: direct kernel programming or queue-manager-mediated programming.
2. Load kernel instruction base, thread-index base/size per dimension, and SRF values.
3. Configure fetch/memory side attributes such as icache base, AXI user fields, LUT bases, and bandwidth limits.
4. Launch or gate execution with `TPC_CMD` and `TPC_EXECUTE`, and monitor `STATUS`, interrupt state, stall state, and inflight counters.
5. Use debug-memory and MBIST facilities for specialized inspection rather than routine execution.

## Dependencies
At compile time the file depends only on the C preprocessor. At runtime it depends on Gaudi driver code that performs MMIO against TPC3 and knows each register's field encoding. The auto-generated notice indicates the file should be treated as derived hardware interface data.

## Integration Points
- TPC3 dispatch/setup code consumes the `KERNEL_*` and `QM_*` programming images.
- Fault and interrupt handling consume `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, and `STATUS`.
- Performance or bring-up code uses cache, rate-limit, LUT, and inflight-counter registers.
- Debug/test tooling uses `DBGMEM_*` and `FUNC_MBIST_*`.
- Multi-instance TPC orchestration must keep TPC3 isolated from TPC1/TPC2 because the symbolic namespace and base offsets are instance-specific even though the layout is structurally identical.

## Risks
- Structural similarity across TPC instances raises the risk of programming the wrong block when sharing helper code.
- Descriptor setup is verbose and repeated, so stale or partially initialized tensor dimensions are a likely source of runtime bugs.
- Split 64-bit address registers and duplicated `KERNEL_*` versus `QM_*` banks make misuse easy and compile-time detection impossible.
- The file gives names and offsets but no field masks, reset values, or semantic comments.
- Because the content is generated, local hand-written assumptions can age badly if hardware metadata changes.

## Test/Build Signals
- Strong build signal: valid include guard and plain macros mean low syntactic risk.
- Strong structural signal: tight regularity across tensor descriptors, SRF blocks, LUT blocks, and diagnostics indicates generator-backed consistency.
- Weak behavioral signal: the file itself provides no direct evidence of tested register semantics.
- Useful runtime evidence would be successful TPC3 workload launch, sane status/interrupt behavior, and stable debug/MBIST access paths when exercised by driver tests.
