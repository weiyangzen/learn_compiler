# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h

## Purpose

This header is an AMDGPU ASIC register offset map for the MMHUB 3.0.1 hardware block. It provides preprocessor constants that name memory-mapped MMHUB registers and assign their register offsets within the ASIC register-space indexing scheme used by AMD GPU driver code.

The file is data-only: it has no functions, no runtime state, and no executable control flow. Its value is in providing stable symbolic names such as `regDAGB0_RDCLI0`, `regMMVM_L2_CNTL`, `regMMVM_INVALIDATE_ENG0_REQ`, and `regMML2TLB_PERFCOUNTER_HI` so other driver code can read or write hardware registers without embedding raw numeric offsets.

## Important APIs/Data Structures

The file exports C preprocessor macros rather than C APIs or structures.

- Include guard: `_mmhub_3_0_1_OFFSET_HEADER`.
- Register offset macros: `#define reg... 0x....` values. These identify register offsets, with the first real register macro `regDAGB0_RDCLI0` at `0x0000` and the last `regMML2TLB_PERFCOUNTER_HI` at `0x0ac9`.
- Base-index companion macros: nearly every register macro has a paired `reg..._BASE_IDX` macro. In this file the companion values are `1`, indicating that consumers should address these offsets through register base index 1.
- Address-block comments: each group is annotated with `// addressBlock:` and `// base address:` comments. These are not compiled, but document the hardware decoder region the following register constants belong to.

The main address blocks covered are:

- `mmhub_dagbdec`, base `0x68000`: DAGB read/write client, virtual-channel, credit, FIFO, SDP, and DAGB performance-counter registers.
- `mmhub_pctldec`, base `0x68e00`: power/control, deep-sleep, register-save, status, and PCTL performance-counter registers.
- `mmhub_l1tlb_mmutcl1pfdec`, `mmhub_l1tlb_mmutcl1pldec`, `mmhub_l1tlb_mmutcl1prdec`, and `mmhub_l1tlb_mmvmtlspfdec`: L1 TLB status, performance-counter, TLS aperture/start/end, invalidate, and fault registers.
- `mmhub_mmutcl2_mmatcl2dec`: ATC L2 control, cache, status, clock/power, and SDP port registers.
- `mmhub_mmutcl2_mmvml2pfdec`, `mmhub_mmutcl2_mmvml2vcdec`, `mmhub_mmutcl2_mmvml2pldec`, and `mmhub_mmutcl2_mmvml2prdec`: VM L2 control, fault, invalidate, context, page-table, and performance-counter registers.
- `mmhub_mmutcl2_mmvmsharedhvdec`, `mmhub_mmutcl2_mmvmsharedpfdec`, and `mmhub_mmutcl2_mmvmsharedvcdec`: shared VM, aperture, framebuffer, AGP, PCI, and clock/busy registers.
- `mmhub_mmutcl2_mmatcl2pfcntrdec`, `mmhub_mmutcl2_mmatcl2pfcntldec`, and `mmhub_mmutcl2_mmatcl2pspdec`: ATC L2 performance-counter and virtualization/IOV registers.
- `mmhub_mmutcl2_mmvml2pspdec`, `mmhub_mmutcl2_mml2tlbpspdec`, `mmhub_mmutcl2_mml2tlbpfdec`, `mmhub_mmutcl2_mml2tlbpldec`, and `mmhub_mmutcl2_mml2tlbprdec`: PSP-facing translation, IOMMU, L2 TLB status, assist, TMZ, credit-safety, and performance-counter registers.

## Control Flow

There is no runtime control flow. Compilation control is limited to the include guard:

1. If `_mmhub_3_0_1_OFFSET_HEADER` is not defined, the header defines it and exposes all register macros.
2. If the header has already been included, the guard prevents duplicate macro definitions.

Operational control flow appears only in consuming code. Typical consumers select a register macro, combine it with its `_BASE_IDX` or a register-base table, then issue an MMIO read/write through AMDGPU register access helpers.

## Dependencies

This header has no `#include` directives and does not depend on local types, functions, enums, or structures. It depends implicitly on the AMD register-generation convention:

- Register names begin with `reg`.
- Offsets are encoded as word-style hexadecimal constants.
- A matching `_BASE_IDX` macro tells driver register access code which hardware base entry to use.
- Register field masks and shifts are expected to live in separate sibling headers, commonly named with `_sh_mask.h`, while this file only supplies offsets.

## Integration Points

The integration surface is the AMDGPU DRM driver's MMHUB register programming path. Code for MMHUB setup, virtual memory, TLB invalidation, fault handling, power management, and performance monitoring can include this header to access MMHUB 3.0.1 registers by name.

Important consumer patterns include:

- VM and page-table setup using `regMMVM_CONTEXT*_CNTL`, `regMMVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `regMMVM_CONTEXT*_PAGE_TABLE_START_ADDR_*`, and `regMMVM_CONTEXT*_PAGE_TABLE_END_ADDR_*`.
- TLB invalidation using `regMMVM_INVALIDATE_ENG*_SEM`, `regMMVM_INVALIDATE_ENG*_REQ`, `regMMVM_INVALIDATE_ENG*_ACK`, and address-range registers.
- Fault diagnostics using protection-fault, dummy-page-fault, IOMMU-fault, and translation-fault registers.
- Power and clock handling using `PCTL`, `CGTT_CLK_CTRL`, `MEM_POWER_LS`, and busy-control registers.
- Performance monitoring using DAGB, PCTL, L1, VM L2, ATC L2, and L2 TLB performance-counter configuration/result registers.

The header should be kept synchronized with any companion MMHUB 3.0.1 mask/shift headers and with ASIC-specific register-base definitions. A mismatch between offset, mask, and base-index headers can compile cleanly but program the wrong hardware register.

## Risks

- Raw numeric correctness is critical. An incorrect offset can cause reads or writes to target a different MMHUB register while still compiling successfully.
- `_BASE_IDX` consistency matters. The file consistently uses base index `1`; if the ASIC register base table changes or a consumer assumes a different base, MMIO operations can be displaced.
- The file is likely generated from hardware register descriptions. Manual edits risk breaking alignment with upstream/generated register maps.
- Many macro families are dense and index-based, such as contexts `0..15`, invalidate engines `0..17`, TLS entries `0..37`, and client registers. Off-by-one additions or omissions are easy to miss in review.
- Comments provide base addresses but are not machine-checked by the compiler. If comments drift from macro values, reviewers may be misled even though compilation succeeds.
- Register access side effects are determined by hardware, not this header. A consumer can accidentally trigger invalidation, fault handling, performance-counter behavior, or power-state changes by writing the wrong symbolic register.

## Test/Build Signals

Build-level signals are limited because this header contains only macros:

- A C compile that includes the header validates preprocessing syntax, the include guard, and duplicate macro compatibility.
- AMDGPU driver builds validate that referenced MMHUB 3.0.1 offset macro names exist.
- There are no direct unit tests in this file and no runtime behavior to exercise in isolation.

Useful validation signals for changes to this file would include:

- Regenerating the header from the authoritative AMD register database and comparing output.
- Building AMDGPU code paths that include MMHUB 3.0.1 headers.
- Running hardware or simulator tests that cover VM setup, TLB invalidation, MMHUB fault reporting, power-state transitions, and MMHUB performance counters.
- Static checks that every non-guard register macro has a matching `_BASE_IDX` macro and that indexed register families have the expected contiguous ranges.
