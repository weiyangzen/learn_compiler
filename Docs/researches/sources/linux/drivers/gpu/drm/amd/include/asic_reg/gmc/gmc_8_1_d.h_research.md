# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h

## Purpose

`gmc_8_1_d.h` is a generated register address catalog for AMD GMC 8.1 hardware. It exposes symbolic names for memory-controller, VM, ATC, hub, crossbar, sequencing, training, debug, performance, and MCIF writeback registers. The file does not implement behavior; its value is that call sites can use stable `mm...` and `ix...` names instead of embedding raw register offsets in driver logic.

The header is guarded by `GMC_8_1_D_H` and is intended to be included by AMDGPU code that knows how to read or write ASIC registers through the common register access helpers.

## Important APIs/Data Structures

This file defines preprocessor constants only. Important groups include:

- General GMC and arbitration registers such as `mmMC_CONFIG`, `mmMC_ARB_*`, `mmMC_ARB_DRAM_TIMING*`, `mmMC_ARB_RFSH_*`, `mmMC_ARB_PM_CNTL`, `mmMC_ARB_BUSY_STATUS`, `mmMC_ARB_HARSH_*`, and GRUB priority registers.
- Client interface and hub registers such as `mmMC_CITF_*`, `mmMC_HUB_*`, read request entries (`mmMC_HUB_RDREQ_*`), write data path entries (`mmMC_HUB_WDP_*`), and write-return entries (`mmMC_HUB_WRRET_*`).
- VM aperture, framebuffer, AGP, TLB, page-table, page-fault, and context registers including `mmMC_VM_*`, `mmVM_L2_*`, `mmVM_CONTEXT*_CNTL`, `mmVM_CONTEXT*_PAGE_TABLE_*`, `mmVM_INVALIDATE_*`, and `mmVM_CONTEXT*_PROTECTION_FAULT_*`.
- Crossbar and peer-routing definitions including `mmMC_XPB_*` and `mmMC_XBAR_*`.
- ATC/ATS address-translation definitions such as `mmATC_VM_APERTURE*`, `mmATC_ATS_*`, `mmATC_L2_*`, `mmATC_L1*`, and `mmATC_VMID*_PASID_MAPPING`.
- GMCON and MC sequencer definitions including `mmGMCON_*`, `mmMC_SEQ_*`, `mmMC_PMG_*`, `mmMC_IO_*`, `mmMC_TRAIN_*`, BIST registers, memory PLL registers (`mmMPLL_*`), and dynamic link/latency-balance registers (`mmMC_DLB_*`).
- Indirect debug table indices beginning with `ixMC_TSM_DEBUG_*` and `ixMC_IO_DEBUG_*`; these are paired with index/data registers such as `mmMC_SEQ_TSM_DEBUG_INDEX`, `mmMC_SEQ_TSM_DEBUG_DATA`, `mmMC_SEQ_IO_DEBUG_INDEX`, and `mmMC_SEQ_IO_DEBUG_DATA`.
- MCIF writeback aliases such as `mmMCIF_WB_*` plus instance-specific `mmMCIF_WB0_*`, `mmMCIF_WB1_*`, and `mmMCIF_WB2_*` names.

There are no C structs, functions, inline helpers, or typed enums in this file.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard.

Driver control flow enters indirectly when AMDGPU components use these constants with register access macros. Typical usage patterns are: select a symbolic register name, combine it with masks and shifts from companion headers, issue a register read/write, then poll status or update cached driver state. For indexed debug registers, code normally writes an `ixMC_*` selector to an index register and then reads or writes the paired data register.

## Dependencies

This header has no `#include` dependencies. Its practical dependencies are external:

- Register access helpers supplied elsewhere in the AMDGPU driver.
- Companion shift/mask definitions, especially the matching `gmc_8_1_sh_mask.h`, for field-level packing and extraction.
- Optional value enums from `gmc_8_1_enum.h` when programming fields whose legal values are enumerated.
- Correct ASIC family selection; these offsets are specific to GMC 8.1 and should not be used blindly for other GMC generations.

## Integration Points

The constants integrate with low-level AMDGPU initialization, resume, reset, memory management, virtual memory setup, interrupt/fault handling, performance monitoring, and display/video writeback code. They provide the address layer for operations such as:

- Programming framebuffer and aperture bounds.
- Configuring VM L2, VM contexts, page-table base/start/end addresses, and invalidation registers.
- Reading protection-fault status and faulting client/address registers.
- Managing hub client credit, arbitration, crossbar routing, and memory-controller timing/power registers.
- Inspecting debug state through sequencer, IO, TSM, ATC, hub, and VM debug/status registers.
- Configuring MCIF writeback buffer addresses, status, pitch, urgency, and arbitration for multiple writeback instances.

Because the file contains only numeric contracts, integration correctness depends on consumers selecting the matching header for the active ASIC and pairing each address with the correct field layout.

## Risks

- Register offsets are hardware contracts. A wrong value can silently program the wrong block, causing display corruption, VM faults, hangs, or power-management instability.
- Many names are similar across generations and instances. Accidentally mixing `gmc_8_1_d.h` with masks or enum values from another generation can compile cleanly while producing invalid register programming.
- Instance aliases such as generic `mmMCIF_WB_*` and explicit `mmMCIF_WB0_*` share offsets for instance 0, while instances 1 and 2 use offset windows. Code that assumes all aliases are interchangeable may only work for the first instance.
- Indexed debug constants are not direct MMIO register addresses. Treating `ixMC_IO_DEBUG_*` values as `mm...` addresses would target the wrong access path.
- The file provides no type safety, range checking, or semantic validation; the compiler only sees integer macros.

## Test/Build Signals

Useful signals are mostly compile-time and hardware-integration oriented:

- A kernel or driver build that includes AMDGPU GMC 8.1 paths should compile without undefined `mm...` or `ix...` names.
- Static checks should not report duplicate macro definitions that conflict within this header's include scope.
- Runtime bring-up on matching hardware should successfully initialize VM apertures, program page tables, invalidate VM contexts, and avoid repeated VM protection faults.
- Register readback or debugfs-style diagnostics should show expected values at the symbolic offsets used by the driver.
- Fault injection or error-path tests around VM faults, ATC faults, and MCIF writeback should exercise the status registers named in this header.
