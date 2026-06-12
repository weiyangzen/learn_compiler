# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h

## Purpose

`gmc_6_0_d.h` is the register-address definition header for AMD's GMC 6.0 block in the Linux DRM AMD GPU driver tree. It maps symbolic preprocessor names to numeric register offsets for the graphics memory controller, virtual memory, address translation, memory PLL, memory-controller sequencer, memory-controller arbitration, debug, performance, and crossbar/aperture registers.

The file contains no executable implementation. Its role is to provide a stable compile-time register map so driver code can use names such as `mmVM_L2_CNTL`, `mmVM_INVALIDATE_REQUEST`, `mmATC_ATS_CNTL`, `mmMC_SEQ_CNTL`, `mmMC_ARB_RAMCFG`, and `ixMC_IO_DEBUG_DQB0L_RXPHASE_D0` instead of raw hexadecimal offsets.

## Important APIs/Data Structures

The exported API is the guarded macro namespace under `GMC_6_0_D_H`. The file defines 1,248 preprocessor constants:

- `ixMC_*`: 524 indexed or indirect memory-controller debug identifiers, dominated by `ixMC_IO_DEBUG_*` signal-lane tuning registers and `ixMC_TSM_DEBUG_*` trace/state-machine debug registers.
- `mmMC_*`: 585 direct memory-controller register offsets covering arbitration, DRAM timing/configuration, BIST, performance counters, memory-controller sequencer state, shared channel controls, and XPB/crossbar routing.
- `mmVM_*`: 56 virtual-memory register offsets covering VM L2 control/status, context controls, page-table base/start/end addresses, protection-fault addresses/status, dummy-page fault handling, invalidation request/response, PRT apertures, and identity aperture configuration.
- `mmATC_*`: 43 address-translation/cache register offsets for ATS control/status, VM apertures, L1/L2 TLB controls, fault status, and VMID-to-PASID mappings.
- Smaller families include `mmGMCON_*` graphics-memory-controller control/status registers, `mmMPLL_*` memory PLL registers, `mmMCLK_PWRMGT_CNTL`, `mmDLL_CNTL`, and `mmCC_MC_MAX_CHANNEL`.

There are no C structs, enums, functions, inline helpers, or typed declarations. The data structure is effectively a generated-style symbol table from register names to integer offsets.

## Control Flow

There is no runtime control flow in this header. The only conditional structure is the include guard:

- `#ifndef GMC_6_0_D_H`
- `#define GMC_6_0_D_H`
- register macro definitions
- `#endif`

At build time, the C preprocessor expands these macros into whichever driver translation units include this generation-specific register map. At runtime, all behavior is supplied by callers that pass the constants to AMDGPU register read/write helpers, indexed-register access paths, VM setup code, memory-controller initialization, power-management routines, reset handling, or debug/performance paths.

## Dependencies

The header has no `#include` directives and does not depend on C types or declarations. Its direct dependency is only the C preprocessor.

Its practical dependencies are contractual:

- The numeric offsets must match the GMC 6.0 hardware register specification.
- Callers need the matching bitfield/mask definitions, typically a companion `gmc_6_0_sh_mask.h`-style header, when they need field shifts, masks, reset values, or packed-bit interpretation.
- AMDGPU register access helpers must interpret the `mm*` and `ix*` prefixes correctly. `mm*` names are direct register offsets; `ix*` names are for indexed or indirect register windows such as memory I/O debug selectors.
- Higher-level ASIC selection code must include this header only for hardware whose memory-controller and VM register layout is GMC 6.0-compatible.

## Integration Points

This file integrates passively with the AMDGPU driver by providing the address constants used by active code elsewhere:

- VM setup and invalidation code uses `mmVM_L2_*`, `mmVM_CONTEXT*_CNTL`, `mmVM_CONTEXT*_PAGE_TABLE_*`, `mmVM_INVALIDATE_REQUEST`, `mmVM_INVALIDATE_RESPONSE`, and protection-fault registers.
- GPU virtual-address aperture and ATS/PASID handling use `mmATC_VM_APERTURE*`, `mmATC_ATS_*`, `mmATC_L1*`, `mmATC_L2_*`, and `mmATC_VMID*_PASID_MAPPING`.
- Memory-controller initialization and timing logic use `mmMC_SEQ_*`, `mmMC_ARB_*`, `mmMC_SHARED_*`, `mmMC_CITF_*`, `mmMC_HUB_*`, `mmMC_RD_*`, and `mmMC_WR_*` register families.
- Memory clock, PLL, and power-management flows use `mmMPLL_*`, `mmMCLK_PWRMGT_CNTL`, `mmDLL_CNTL`, and related GMC control registers.
- Diagnostics, hardware bring-up, training, and low-level debug paths use the large `ixMC_IO_DEBUG_*` and `ixMC_TSM_DEBUG_*` families, plus performance-counter and BIST registers.
- Crossbar, XDMA, and aperture routing logic can use the `mmMC_XPB_*` family for peer/aperture and router-map configuration.

Because the file exposes untyped macros, integration errors generally surface at the call site as incorrect hardware access rather than as compile-time type errors in this header.

## Risks

- Register offset mistakes are high impact. A wrong value can make the driver read unrelated status or write unrelated control state, potentially causing VM faults, failed memory initialization, GPU hangs, bad recovery behavior, or silent data corruption.
- The `mm*` versus `ix*` split matters. Passing an indexed memory-controller debug identifier to a direct MMIO helper, or a direct register offset to an indexed helper, can compile cleanly while accessing the wrong target.
- This file provides addresses only. It does not encode register width, access permissions, write-one-to-clear behavior, volatile/latch semantics, sequencing requirements, or bitfield layout.
- Repetitive lane/channel/register families such as `ixMC_IO_DEBUG_DQB*`, `mmMC_ARB_*`, `mmMC_SEQ_*`, and `mmVM_CONTEXT*` are susceptible to copy/paste or generation drift because adjacent names and offsets differ by small increments.
- Manual edits risk diverging from the authoritative generated ASIC register data and from companion mask/shift headers.
- Renaming or removing a macro is source-breaking for all generation-specific driver code that includes the GMC 6.0 register map.

## Test/Build Signals

- A kernel or module build that reaches the AMDGPU GMC 6.0 path verifies that the header preprocesses successfully and that expected macro names remain available.
- Duplicate macro-definition warnings, undefined-symbol build failures in consumers, or include-guard mistakes would be immediate compile-time signals.
- Static validation can check that all entries follow expected `mm`/`ix` naming conventions, that duplicate macro names are absent, and that repetitive VM context, ATC VMID, memory-channel, and debug-lane sequences have consistent offsets.
- Runtime confidence requires exercising GMC 6.0 hardware paths: VM context setup, page-table programming, VM invalidation, protection-fault reporting, ATS/PASID mapping, memory-controller initialization, memory clock or PLL transitions, reset/recovery, BIST, and debug/performance counter reads.
- There are no standalone unit-testable functions in this file; semantic correctness is validated by matching hardware documentation and by successful integration testing on compatible AMD GPUs.
