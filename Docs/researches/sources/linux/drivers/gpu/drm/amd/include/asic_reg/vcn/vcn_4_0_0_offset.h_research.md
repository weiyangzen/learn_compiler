# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_offset.h

## Purpose
This header is the VCN 4.0.0 register-offset map for the AMD DRM driver. It assigns symbolic names to Video Core Next decode, JPEG, memory-interface, power-gating, scheduler, and indirect-register offsets so driver code can address hardware registers through generated macros rather than embedding numeric offsets at call sites.

The file is data-only: it declares no functions and owns no runtime state. Its main value is preserving the hardware register contract for the VCN 4.0.0 block, including the grouping comments that identify address blocks and base addresses.

## Important APIs/Data Structures
- Include guard: `_vcn_4_0_0_OFFSET_HEADER` prevents duplicate macro definition when included by multiple AMDGPU headers or C files.
- Direct register macros: `reg*` names map to 32-bit register offsets, such as `regUVD_TOP_CTRL`, `regUVD_RB_BASE_LO`, `regUVD_VCPU_CNTL`, `regUVD_JRBC_RB_CNTL`, `regUVD_JPEG_CNTL`, `regUVD_PGFSM_CONFIG`, and `regVCN_MES_MDBOUND_HI`.
- Base-index macros: each direct `reg*` entry is paired with a `<register>_BASE_IDX` macro. In this file those base-index values are `1`, allowing AMDGPU register access helpers to combine a register offset with the correct register-base table entry.
- Indirect index macros: the `uvdctxind` and `lmi_adp_indirect` sections use `ix*` names such as `ixUVD_SW_SCRATCH_00` and `ixUVD_MEMCHECK_SYS_INT_EN`. These represent offsets for indirect register windows rather than direct MMIO register names.
- Address-block metadata: comments divide the file into hardware blocks such as `uvd0_uvddec`, `uvd0_ecpudec`, `uvd0_uvd_rbcdec`, `uvd0_lmi_adpdec`, `uvd0_jpegnpdec`, `uvd0_uvd_pg_dec`, `uvd0_mmsch_dec`, `uvd0_slmi_adpdec`, `uvdctxind`, and `lmi_adp_indirect`.

## Control Flow
There is no executable control flow. The C preprocessor exposes constants to the translation units that include this header.

At build time, include expansion makes the symbolic register names available. At runtime, the effective control flow lives in AMDGPU VCN code that passes these macros to register read, write, polling, reset, firmware, ring-buffer, interrupt, JPEG, memory-interface, or scheduler setup helpers. The ordering in this file follows the hardware register layout, not a software execution sequence.

## Dependencies
- Depends only on the C preprocessor and the local AMDGPU convention for generated ASIC register headers.
- Does not include other headers and does not require types, functions, structs, or enums.
- Relies on external AMDGPU register-access infrastructure to interpret `reg*` offsets together with `_BASE_IDX` values.
- Pairs with sibling VCN 4.0.0 headers that normally define masks, shifts, default values, or related register metadata; this file supplies offsets only.

## Integration Points
- VCN initialization code can use control and reset registers such as `regUVD_CNTL`, `regUVD_SOFT_RESET`, and `regUVD_MMSCH_SOFT_RESET`.
- Ring and command submission paths can use `regUVD_RB_BASE_LO`, `regUVD_RB_BASE_HI`, `regUVD_RB_SIZE`, `regUVD_RBC_RB_CNTL`, write-pointer polling registers, semaphore registers, and related `RBC` entries.
- Firmware and VCPU paths can use `regUVD_GPCOM_*`, `regUVD_DRV_FW_MSG`, `regUVD_FW_DRV_MSG_ACK`, cache-region registers, VCPU control registers, and VCPU interrupt registers.
- Interrupt paths can use `regUVD_VCPU_INT_*`, `regUVD_SUVD_INT_*`, `regUVD_SYS_INT_*`, JPEG interrupt registers, and scheduler interrupt status/data entries.
- JPEG-specific paths can use the `uvd0_jpegnpdec`, `uvd0_uvd_jrbc_dec`, `uvd0_uvd_jmi_dec`, and JPEG common sections for JPEG ring, memory, tiling, status, and clock-gating registers.
- Power-management and clock-gating paths can use CGC, PGFSM, power-status, and memory-interface registers across the decode, JPEG, LMI, and scheduler sections.

## Risks
- Any incorrect numeric offset can direct a register access to the wrong hardware location, causing hangs, failed firmware boot, broken video decode/encode, interrupt loss, memory corruption, or GPU reset storms.
- Repeated aliases are intentional in several blocks, for example multiple SUVD clock-gating names sharing the same offset. Mechanical deduplication would remove useful hardware-domain names and could break callers that expect those symbols.
- The `_BASE_IDX` pairing is part of the AMDGPU register access ABI. Changing base indices independently of the register base table can silently retarget otherwise correct offsets.
- The `reg*` and `ix*` namespaces are semantically different. Treating indirect `ix*` offsets as direct MMIO offsets would access the wrong path.
- Because this is a generated-style hardware contract, formatting-only or sorting edits can make future vendor drops harder to compare and can disturb address-block locality.

## Test/Build Signals
- Compile coverage is the first signal: missing, renamed, or duplicated macros surface as C preprocessor or compiler errors in AMDGPU VCN users.
- Kernel build warnings can reveal include-order or macro-collision problems, although this header itself has no standalone compilation unit.
- Runtime validation comes from GPU bring-up and media workloads: VCN firmware loading, ring tests, JPEG tests, interrupt delivery, suspend/resume, reset recovery, and video decode/encode exercise the offsets.
- Hardware register traces or MMIO read/write logs are the practical way to confirm that a symbolic macro resolves to the expected address-block offset.
- Static checks should preserve the pattern that every direct `reg*` offset has the matching `_BASE_IDX` companion while indirect `ix*` offsets do not.
