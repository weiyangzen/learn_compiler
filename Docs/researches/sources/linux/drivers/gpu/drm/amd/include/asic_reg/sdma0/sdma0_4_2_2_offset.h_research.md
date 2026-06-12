# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_offset.h

## Purpose

`sdma0_4_2_2_offset.h` is a generated-style AMDGPU hardware register offset header for the SDMA0 engine, versioned for the `4_2_2` SDMA register layout. It names the MMIO register offsets for the `sdma0_sdma0dec` address block, whose comment records base address `0x4980`.

The file does not implement driver behavior. Its purpose is to provide stable preprocessor symbols that other AMDGPU SDMA code can pass to register read/write helpers, packet setup paths, reset paths, interrupt/status handling, and debug or virtualization flows without embedding numeric offsets directly in C code.

## Important APIs/Data Structures

This header exposes C preprocessor constants, not functions or structs. Every hardware register symbol is paired with a `*_BASE_IDX` symbol. The register macros follow the `mmSDMA0_*` naming convention and the base-index macros follow `mmSDMA0_*_BASE_IDX`; all base-index values in this file are `0`.

Important groups include:

- Header guard `_sdma0_4_2_2_OFFSET_HEADER`, which prevents duplicate inclusion.
- SDMA microcode and global control offsets, including `mmSDMA0_UCODE_ADDR`, `mmSDMA0_UCODE_DATA`, `mmSDMA0_CNTL`, `mmSDMA0_STATUS_REG`, `mmSDMA0_STATUS1_REG`, `mmSDMA0_STATUS2_REG`, `mmSDMA0_STATUS3_REG`, and `mmSDMA0_VERSION`.
- VM, virtualization, and context ownership offsets, including `mmSDMA0_VM_CNTL`, `mmSDMA0_VM_CTX_LO`, `mmSDMA0_VM_CTX_HI`, `mmSDMA0_ACTIVE_FCN_ID`, `mmSDMA0_VIRT_RESET_REQ`, `mmSDMA0_VF_ENABLE`, and GPU IOV violation log registers.
- Power, clock, and low-power controls, including `mmSDMA0_POWER_CNTL`, `mmSDMA0_CLK_CTRL`, `mmSDMA_POWER_GATING`, `mmSDMA_PGFSM_CONFIG`, `mmSDMA_PGFSM_WRITE`, `mmSDMA_PGFSM_READ`, `mmSDMA0_POWER_CNTL_IDLE`, and `mmSDMA0_ULV_CNTL`.
- Memory, UTCL1, atomic, error, EDC, and performance registers, including `mmSDMA0_GB_ADDR_CONFIG`, `mmSDMA0_ATOMIC_CNTL`, `mmSDMA0_UTCL1_CNTL`, `mmSDMA0_ERROR_LOG`, `mmSDMA0_EDC_CONFIG`, `mmSDMA0_EDC_COUNTER`, `mmSDMA0_PERFMON_CNTL`, and `mmSDMA0_PERFCOUNTER*_RESULT`.
- Repeated queue/context register blocks for `GFX`, `PAGE`, and `RLC0` through `RLC7`. Each block defines ring-buffer, indirect-buffer, pointer, polling, context-status, doorbell, watermark, CSA address, preemption, AQL, minor-pointer-update, mid-command data, and mid-command control offsets.

There are 1,022 `mm...` macro definitions in the file when counting both register offsets and their `*_BASE_IDX` companions. The offsets span from early global SDMA registers at `0x0000` through the last RLC7 mid-command control register at `0x03e1`.

## Control Flow

There is no executable control flow in this header. Inclusion is controlled only by the preprocessor guard:

1. If `_sdma0_4_2_2_OFFSET_HEADER` is not defined, the file defines it.
2. The compiler/preprocessor then sees a sequence of register offset macros.
3. The file ends with `#endif`.

Runtime control flow is owned by source files that include this header or an aggregate AMDGPU register header. Those consumers select a register macro, combine it with the expected register-access path for the ASIC generation, and perform reads, writes, polling, or bitfield manipulation using companion mask/shift headers and AMDGPU register helper macros.

## Dependencies

This file has no `#include` directives and no dependency on C types. Its only direct dependencies are the C preprocessor and the assumption that consumers understand the AMDGPU register naming convention.

Practical consumers normally need additional context not provided here:

- Register bitfield mask/shift headers for SDMA0 4.2.2, because this file only gives offsets and base indices.
- AMDGPU register access helpers/macros that translate `mm...` offsets and `*_BASE_IDX` values into actual MMIO accesses.
- ASIC discovery or IP-version code that chooses the SDMA 4.2.2 register layout for the target GPU.
- SDMA engine code that maps logical queues, rings, doorbells, and firmware operations onto the corresponding `GFX`, `PAGE`, and `RLC*` register blocks.

## Integration Points

The primary integration point is AMDGPU's SDMA hardware programming layer. SDMA setup code can use the global control offsets to load microcode, configure power and clock behavior, initialize VM/context state, and query engine status. Queue setup paths can use the repeated queue-context blocks to program ring-buffer base addresses, read/write pointers, doorbell offsets, indirect-buffer state, polling addresses, and AQL controls.

The repeated layout supports multiple SDMA execution contexts:

- `GFX` registers cover the graphics-facing SDMA queue block.
- `PAGE` registers cover page or paging-related SDMA operations.
- `RLC0` through `RLC7` provide additional run-list/controller queue contexts with matching register shapes and regularly spaced offset ranges.

Debug, diagnostics, and recovery code can integrate through status, error, EDC, performance-counter, GPU IOV violation, preemption, and mid-command registers. Power-management code can integrate through the SDMA power-gating, clock, idle, ULV, and PGFSM offsets.

## Risks

The central risk is numeric correctness. These constants describe hardware ABI, so a wrong offset can cause writes to the wrong register, failed engine initialization, corrupted queues, broken doorbells, hangs, or misleading diagnostics.

Because the file has no type checking, consumers can accidentally pair an offset with the wrong bitfield definitions or use a macro from a different SDMA/IP version. The repeated `GFX`, `PAGE`, and `RLC*` blocks reduce manual duplication in hardware design terms, but they also make copy/paste mistakes hard to notice during code review. The `*_BASE_IDX` values are all `0` here; if future register access paths require a different base index, stale constants would silently misaddress registers.

Another risk is over-interpreting this header. It names registers but does not document field semantics, ordering requirements, delays, reset sequencing, or firmware expectations. Correct runtime behavior depends on including code using these offsets with the proper masks, shifts, polling conditions, and ASIC-specific sequencing.

## Test/Build Signals

Build coverage comes from compiling AMDGPU source files that include the SDMA 4.2.2 register headers. Since this file contains only preprocessor definitions, compile failures are most likely to catch missing macro names, malformed definitions, duplicate include-guard issues, or syntax damage.

Useful validation signals include:

- Successful kernel or AMDGPU module compilation for configurations that enable AMDGPU and select ASICs using SDMA 4.2.2.
- No preprocessor or compiler errors from source files that reference `mmSDMA0_*` or `*_BASE_IDX` symbols.
- Runtime SDMA initialization logs showing successful firmware loading, ring setup, doorbell configuration, and queue enablement on matching hardware.
- Passing GPU memory copy, paging, VM, and queue submission tests that exercise SDMA rings.
- Stable suspend/resume, reset, virtualization, and power-management tests, because this header includes offsets used by power, VM, VF, IOV, and recovery paths.
- Debugfs or register-dump output matching expected SDMA0 offsets for the target ASIC generation.
