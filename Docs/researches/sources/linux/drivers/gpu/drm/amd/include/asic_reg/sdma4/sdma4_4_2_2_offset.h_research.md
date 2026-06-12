# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h

## Purpose

This generated AMDGPU register-offset header defines the SDMA4 instance register map for the `sdma4_4_2_2` ASIC block. It contains preprocessor constants that name SDMA4 MMIO register offsets relative to the `sdma4_sdma4dec` address block, whose comment records base address `0x7a000`. The file has no executable logic; its role is to give driver code a stable compile-time contract for programming SDMA microcode, VM controls, status registers, ring buffers, indirect buffers, doorbells, preemption state, and per-queue mid-command save/restore registers.

## Important APIs/Data Structures

- Header guard: `_sdma4_4_2_2_OFFSET_HEADER`.
- Register macros use the `mmSDMA4_<REGISTER>` form, for example `mmSDMA4_CNTL`, `mmSDMA4_GFX_RB_CNTL`, and `mmSDMA4_RLC7_MIDCMD_CNTL`.
- Each register macro is paired with a `mmSDMA4_<REGISTER>_BASE_IDX` macro. This file defines 507 register-offset macros and 507 matching base-index macros; all base indices are `1`.
- The first register group covers SDMA-wide controls and status from offsets `0x0000` through `0x0062`, including microcode address/data, VM context, virtualization controls, public/context register type masks, power/clock/control registers, UTCL1/XNACK controls, error logging, dummy registers, performance counters, IOV violation logs, and EDC/atomic support.
- The queue context groups start at `mmSDMA4_GFX_RB_CNTL` offset `0x0080`, `mmSDMA4_PAGE_RB_CNTL` offset `0x00d8`, and `mmSDMA4_RLC0_RB_CNTL` through `mmSDMA4_RLC7_RB_CNTL` at offsets `0x0130`, `0x0188`, `0x01e0`, `0x0238`, `0x0290`, `0x02e8`, `0x0340`, and `0x0398`.
- Each queue window follows the same broad structure: ring-buffer control/base/read-pointer/write-pointer registers, write-pointer polling registers, indirect-buffer control/base/size registers, skip/context/doorbell registers, status and watermark registers, context-save-area address registers, IB-sub-remain and preemption registers, AQL/minor-pointer-update controls, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time symbol selection by the AMDGPU SDMA implementation: driver code includes the ASIC-appropriate generated offset header, selects a macro for the SDMA register it needs, combines it with the base-index-aware register access layer, and performs the MMIO read or write. Runtime sequencing such as loading SDMA firmware, initializing ring buffers, enabling doorbells, polling status, handling preemption, and saving mid-command state is implemented in consumer source files; this header supplies the numeric offsets those paths use.

The repeated queue windows imply a conventional programming sequence for each queue family. Consumers configure `RB_*` registers for queue memory, program `IB_*` registers for indirect command buffers, enable doorbell and polling behavior, monitor `STATUS` and `CONTEXT_STATUS`, and use preemption or `MIDCMD_*` state when context switching or recovering work. The GFX, PAGE, and RLC0-RLC7 groups share names and spacing, so code can often use macro tables or per-queue switch logic while still relying on fixed generated names.

## Dependencies

- The companion mask/shift header for this register generation is expected to be `sdma4_4_2_2_sh_mask.h`; this file provides register addresses while the companion header provides bit-field encodings.
- Consumers depend on AMDGPU register access helpers that understand `mm*` register macros and `_BASE_IDX` values. The offset value alone is not a complete physical address; it is used with the selected base index and the SDMA address block base.
- The values are specific to the `sdma4_sdma4dec` block at base `0x7a000` and to this SDMA4 4.2.2 register layout.
- The header uses only C preprocessor definitions and a guard, so it has no type, function, or include dependencies of its own.

## Integration Points

- SDMA firmware loading and verification paths integrate through `mmSDMA4_UCODE_ADDR`, `mmSDMA4_UCODE_DATA`, `mmSDMA4_UCODE_CHECKSUM`, `mmSDMA4_VERSION`, and related status registers.
- GPU memory-management and virtualization paths integrate through `mmSDMA4_VM_CNTL`, `VM_CTX_*`, `VF_ENABLE`, `VIRT_RESET_REQ`, `MMHUB_CNTL`, `GB_ADDR_CONFIG`, UTCL1 controls, XNACK status, physical-address registers, and GPU IOV violation logs.
- Ring scheduling and queue submission integrate through the GFX, PAGE, and RLC queue windows, especially `RB_BASE`, `RB_RPTR`, `RB_WPTR`, `RB_WPTR_POLL_*`, `IB_*`, `DOORBELL`, `DOORBELL_OFFSET`, and `STATUS` registers.
- Preemption, context switching, and recovery logic integrate through `CONTEXT_STATUS`, `CSA_ADDR_*`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `MINOR_PTR_UPDATE`, and `MIDCMD_*` registers for each queue context.
- Diagnostics and performance tooling can use `STATUS*_REG`, `ERROR_LOG`, EDC counters, `PERFMON_CNTL`, `PERFCOUNTER*_RESULT`, and queue-level status/doorbell-log registers.

## Risks

- These offsets are ASIC-specific. Including this header for the wrong SDMA revision can compile cleanly while directing MMIO accesses to incorrect hardware registers.
- All `_BASE_IDX` values are `1`; code that assumes another base index, or hard-codes physical addresses without the register access layer, can address the wrong block.
- The file is generated constant data. Hand edits risk desynchronizing offsets from AMD's hardware register database and from the companion bit-mask header.
- The queue windows are repetitive but not safe to infer blindly from arithmetic in all cases. There are gaps between subgroups, and future generated variants may add, omit, or move registers while preserving similar names.
- Register names expose low-level controls for firmware, VM, doorbells, and preemption. Incorrect writes can cause firmware load failures, command submission stalls, GPU hangs, bad virtualization isolation, or misleading diagnostics.

## Test/Build Signals

- Build signal: AMDGPU SDMA code targeting this ASIC should compile without undefined `mmSDMA4_*` or duplicate-definition errors when this header is selected.
- Header hygiene signal: repeated inclusion in one translation unit should be harmless due to `_sdma4_4_2_2_OFFSET_HEADER`.
- Static consistency signal: every non-`_BASE_IDX` `mmSDMA4_*` register macro has a matching `_BASE_IDX` macro, and this file currently has a one-to-one count of 507 register macros to 507 base-index macros.
- Integration signal: firmware load, SDMA ring initialization, doorbell submission, IB execution, preemption, and reset/recovery paths should progress without register-access faults or SDMA timeout symptoms.
- Regression signal: failures from bad offsets usually surface as firmware checksum/version mismatches, ring read/write pointer stalls, doorbell logs not changing, VM/UTCL1 fault behavior, or queue status registers reporting idle/hung states unexpectedly rather than as direct unit-test failures.
