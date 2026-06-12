# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc1_cfg_regs.h

## Purpose
This auto-generated header is a memory map for the Gaudi `TPC1_CFG` block. It does not implement behavior itself; it publishes MMIO register offsets that driver code can use to program one tensor processor core's execution context, tensor descriptors, launch state, debug hooks, and self-test controls. The register span in this file runs from `0xE46400` through `0xE46E3C`.

## Important APIs/Data Structures
The file's only API surface is a large set of `#define` constants prefixed with `mmTPC1_CFG_`.

- `KERNEL_TENSOR_<0..15>_*`: sixteen tensor descriptor slots, each with low/high base address, padding value, tensor config, and size/stride pairs for dimensions `0..4`.
- `KERNEL_SYNC_OBJECT_*`, `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_<0..4>`, `KERNEL_TID_SIZE_DIM_<0..4>`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`, `KERNEL_SRF_<0..31>`: per-kernel launch metadata, thread index domain, identification, and scalar register file programming.
- `ROUND_CSR`, `PROT`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `LFSR_POLYNOM`, `STATUS`: core-wide control/status state.
- `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`: launch and execution gating registers.
- `ICACHE_BASE_ADDERESS_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`: instruction fetch and memory-system tuning knobs.
- `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, `WQ_CREDITS`: interrupt and queue-credit plumbing.
- `ARUSER_*`, `AWUSER_*`: AXI transaction attribute programming.
- `LUT_FUNC{32,64,128,256}_BASE_ADDR_*`: lookup-table backing memory pointers.
- `TSB_CFG_MAX_SIZE`, `TSB_CFG`, `DBGMEM_*`, inflight counters, `FUNC_MBIST_*`: trace/debug/state buffer and MBIST support.
- `QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_BASE_ADDRESS_*`, `QM_TID_*`, `QM_KERNEL_*`, `QM_SRF_<0..31>`: a second programming image that mirrors the kernel descriptor structure for queue-manager-driven dispatch.

## Control Flow
There is no executable control flow in the header. The implied programming flow is:

1. Populate tensor descriptors for the kernel-facing or QM-facing image.
2. Program kernel code base address, thread-dimension bounds, SRF values, and optional sync-object information.
3. Configure transport-side behavior such as instruction cache base, AXI user bits, LUT backing memory, and rate limits.
4. Trigger work through `TPC_CMD` and `TPC_EXECUTE`, and observe `STATUS`, interrupt registers, stall state, and inflight counters while the hardware runs.
5. Use debug memory and MBIST registers for diagnosis or manufacturing validation rather than ordinary kernel dispatch.

## Dependencies
This header is self-contained apart from standard preprocessing. Its practical dependency is on driver code that includes it and performs MMIO reads/writes against the Gaudi register aperture. The auto-generated banner indicates it depends on an external register-description source rather than hand-maintained C logic.

## Integration Points
- Low-level HabanaLabs Gaudi driver code can include this file to avoid hard-coding TPC1 configuration offsets.
- Launch/setup code for TPC workloads is the expected consumer of the `KERNEL_*` and `QM_*` descriptor families.
- Interrupt handling and fault reporting integrate through `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, and `STATUS`.
- Performance tuning or bring-up code integrates through rate-limit, cache, TSB, and inflight-counter registers.
- Validation and repair tooling integrate through `DBGMEM_*` and `FUNC_MBIST_*`.

## Risks
- The file is pure offsets, so any consumer bug is silent at compile time and becomes a wrong-register MMIO write at runtime.
- The duplicated `KERNEL_*` and `QM_*` descriptor families increase the chance of programming the wrong context image.
- Address split across low/high registers makes 64-bit pointer setup error-prone.
- Multi-dimensional tensor descriptors require coordinated size/stride programming; partial setup could produce hard-to-diagnose data corruption.
- The file is auto-generated, so manual downstream assumptions can drift if the generator changes register order or naming.

## Test/Build Signals
- Strong build signal: include guards are correct and the file is syntactically simple, so compile failures are unlikely unless a consumer misspells macro names.
- Strong structural signal: naming is internally consistent across `KERNEL_*`, `QM_*`, SRF, LUT, debug, and MBIST families, which suggests generation from a formal register database.
- Weak runtime signal: the header alone has no tests, assertions, or inline documentation of field meanings.
- Practical validation would come from successful driver builds plus runtime smoke tests that program TPC1 descriptors, launch execution, and observe status/interrupt behavior without MMIO faults.
