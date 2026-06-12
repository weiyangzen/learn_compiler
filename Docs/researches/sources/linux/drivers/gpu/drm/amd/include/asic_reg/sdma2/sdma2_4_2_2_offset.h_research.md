# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_offset.h

## Purpose

This header is a generated-style AMDGPU register offset map for the SDMA2 instance of the `sdma2_4_2_2` ASIC register block. It declares preprocessor constants for memory-mapped SDMA2 registers in the `sdma2_sdma2dec` address block, whose documented base address is `0x78000`.

The file does not implement behavior. Its purpose is to provide stable symbolic names for register offsets so SDMA setup, queue management, virtualization support, error handling, and diagnostics code can refer to hardware registers without embedding raw offsets throughout driver logic.

## Important APIs/Data Structures

The only exposed interface is a set of C preprocessor macros guarded by `_sdma2_4_2_2_OFFSET_HEADER`.

- Register offset macros use names such as `mmSDMA2_UCODE_ADDR`, `mmSDMA2_CNTL`, `mmSDMA2_GFX_RB_CNTL`, `mmSDMA2_PAGE_IB_SIZE`, and `mmSDMA2_RLC7_MIDCMD_CNTL`.
- Every register offset macro has a matching `<register>_BASE_IDX` macro, and all observed base-index values are `1`.
- The header contains 507 register offset macros and 507 matching `_BASE_IDX` macros.
- The first register offset is `mmSDMA2_UCODE_ADDR` at `0x0000`; the last is `mmSDMA2_RLC7_MIDCMD_CNTL` at `0x03e1`.

The register families visible in the map are:

- Global SDMA2 control/status and microcode registers: `UCODE_*`, `VM_*`, `CNTL`, `STATUS*_REG`, `POWER_CNTL`, `CLK_CTRL`, `PROGRAM`, `FREEZE`, `VERSION`, `ID`, and related public/context register type controls.
- Memory translation and fault-related registers: `UTCL1_*`, `MMHUB_CNTL`, `GB_ADDR_CONFIG*`, `GPU_IOV_VIOLATION_LOG*`, `ERROR_LOG`, and physical address registers.
- Queue contexts for `GFX`, `PAGE`, and `RLC0` through `RLC7`, each with ring-buffer, indirect-buffer, doorbell, status, watermark, preemption, context-save-area, pointer polling, AQL, minor pointer update, and mid-command registers.
- Performance and reliability registers: `PERFMON_CNTL`, `PERFCOUNTER*_RESULT`, `EDC_*`, `F32_*`, and `BA_THRESHOLD`.

## Control Flow

There is no runtime control flow in this file. Inclusion is controlled only by the include guard:

1. If `_sdma2_4_2_2_OFFSET_HEADER` is not defined, the macro body is made visible.
2. The compiler preprocessor expands the register constants at call sites.
3. Driver code using these macros combines the offset and base-index values with AMDGPU register access helpers or generated register tables outside this file.

The logical hardware layout is sequential rather than procedural. Global SDMA2 registers occupy low offsets, the GFX queue block begins at `0x0080`, the PAGE queue block begins at `0x00d8`, and the RLC queue blocks begin at `0x0130` for `RLC0` and continue through `RLC7`.

## Dependencies

This header has no `#include` dependencies and defines no types, functions, or inline helpers. Its practical dependencies are external:

- AMDGPU register access macros/functions that consume `mm*` register symbols and corresponding `_BASE_IDX` values.
- Companion ASIC register headers that define bit fields, masks, shifts, and packet semantics for the same SDMA2 registers.
- Build units in the AMD DRM driver that select this ASIC-specific header for SDMA version `4_2_2`.

Because the file is only macro definitions, it can be included from C source or other headers without linking requirements.

## Integration Points

The main integration point is AMDGPU SDMA hardware programming. Downstream code can use this header to:

- Load or inspect SDMA microcode through `mmSDMA2_UCODE_ADDR`, `mmSDMA2_UCODE_DATA`, and `mmSDMA2_UCODE_CHECKSUM`.
- Configure global SDMA behavior through `mmSDMA2_CNTL`, `mmSDMA2_POWER_CNTL`, `mmSDMA2_CLK_CTRL`, `mmSDMA2_FREEZE`, and related status registers.
- Set up SDMA queue rings through families such as `mmSDMA2_GFX_RB_*`, `mmSDMA2_PAGE_RB_*`, and `mmSDMA2_RLCn_RB_*`.
- Program indirect buffers through `*_IB_CNTL`, `*_IB_RPTR`, `*_IB_OFFSET`, `*_IB_BASE_LO`, `*_IB_BASE_HI`, and `*_IB_SIZE`.
- Handle doorbells through `*_DOORBELL`, `*_DOORBELL_LOG`, and `*_DOORBELL_OFFSET`.
- Manage preemption and context save/restore through `*_PREEMPT`, `*_CONTEXT_STATUS`, `*_CSA_ADDR_LO`, and `*_CSA_ADDR_HI`.
- Inspect error, virtualization, memory translation, and performance state through the `UTCL1`, `GPU_IOV`, `ERROR_LOG`, `EDC`, and performance counter registers.

The repeated layout for `RLC0` through `RLC7` suggests the driver can map multiple SDMA RLC queues using regular register-family patterns, while this header preserves the exact hardware offsets for each queue instance.

## Risks

- These constants are hardware-contract data. A wrong offset or base index can direct reads and writes to the wrong register, causing hangs, failed queue submission, incorrect virtualization behavior, or silent diagnostics errors.
- The file carries no type safety. Misusing a register macro in the wrong access path will not be caught by this header.
- The header provides offsets only, not bit definitions. Correct use depends on matching mask/shift headers for the same SDMA generation.
- The repeated queue blocks are easy to review mechanically but easy to damage with manual edits. Any hand edit should preserve the one-to-one relation between offset macros and `_BASE_IDX` macros.
- All `_BASE_IDX` values are `1`; if a future register block uses multiple base indices, consumers that assume this constant pattern would need review.

## Test/Build Signals

- Preprocessor/build signal: any translation unit that includes this header should compile without additional dependencies because the file has no includes and no declarations requiring external types.
- Macro integrity signal: this snapshot has 507 register offset macros and 507 matching `_BASE_IDX` macros.
- Structural signal: the header is 1043 lines and ends with the include guard `#endif`.
- Behavioral validation is indirect. Meaningful runtime tests would be AMDGPU SDMA initialization, ring setup, indirect-buffer submission, doorbell handling, preemption, VM/memory fault paths, and performance/error counter reads on hardware using the `sdma2_4_2_2` register layout.
- A focused static check can verify that each `mmSDMA2_*` register offset macro has a corresponding `mmSDMA2_*_BASE_IDX` macro and that no unintended checklist markers were introduced in this research report.
