# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h

## Purpose

This header is a generated register-offset map for AMD VCN 2.6.0 hardware. It gives the DRM AMDGPU driver symbolic names for VCN/UVD and JPEG decode/encode registers, with each register represented as a preprocessor macro containing a word offset and a companion `_BASE_IDX` macro selecting the register base index used by the AMD register access helpers.

The file contains no executable code. Its value is as a compile-time hardware contract: C sources can include it and use names such as `regUVD_JPEG_CNTL`, `regUVD_RB_BASE_LO`, or `regUVD_LMI_RE_64BIT_BAR_LOW` instead of embedding numeric offsets.

## Important APIs and Data Structures

The public interface is the macro namespace guarded by `_vcn_2_6_0_OFFSET_HEADER`.

- Register offset macros: `#define reg... 0x....` entries encode offsets relative to their hardware block base. Examples include VCPU cache registers, JPEG ring-buffer registers, LMI 64-bit BAR registers, RBC ring registers, interrupt registers, and UVD scratch/status registers.
- Base-index macros: every visible register offset has a paired `reg..._BASE_IDX` macro. Values in this file are primarily `0` or `1`, matching the address block grouping comments and letting higher-level access macros choose the correct MMIO base.
- Address block comments: the file groups registers under named blocks with documented base addresses. The blocks are `uvd0_ecpudec` at `0x1fd00`, `uvd0_jpegnpdec` at `0x1e200`, `uvd0_lmi_adpdec` at `0x20870`, `uvd0_mmsch_dec` at `0x1e000`, `uvd0_uvd_jmi_dec` at `0x1e500`, `uvd0_uvd_jpeg_common_dec` at `0x1e700`, `uvd0_uvd_jpeg_common_sclk_dec` at `0x1e780`, `uvd0_uvd_jpeg_enc_dec` at `0x1e300`, `uvd0_uvd_jpeg_enc_sclk_dec` at `0x1e380`, `uvd0_uvd_jrbc_dec` at `0x1e400`, `uvd0_uvd_jrbc_enc_dec` at `0x1e480`, `uvd0_uvd_mpcdec` at `0x20310`, `uvd0_uvd_pg_dec` at `0x1f800`, `uvd0_uvd_rbcdec` at `0x20370`, and `uvd0_uvddec` at `0x1fa00`.

There are no C structs, enums, functions, or inline helpers in this file.

## Control Flow

There is no runtime control flow. The only flow-sensitive behavior is preprocessing:

1. The include guard prevents duplicate macro definitions in a single translation unit.
2. The compiler sees the register names as constants after preprocessing.
3. Driver code that includes the header passes these constants to MMIO, indirect-register, ring-buffer, firmware, reset, or interrupt helpers elsewhere in the AMDGPU stack.

Because this file is pure declarations, ordering only matters for readability and for avoiding duplicate macro names; it does not impose initialization sequencing by itself.

## Dependencies

This header has no `#include` dependencies and depends only on the C preprocessor. Its practical dependencies are external and contractual:

- AMDGPU register access code must know how to combine a `reg...` offset with the matching `reg..._BASE_IDX`.
- Neighboring VCN 2.6.0 headers normally provide bit masks, shifts, defaults, or packet definitions for fields inside these registers.
- Hardware documentation or generation inputs define the address block bases and offsets; this file should be treated as generated data rather than hand-maintained logic.

The file also relies on consumers respecting the `reg` macro naming convention used across AMD ASIC register headers.

## Integration Points

The main integration point is AMDGPU VCN/JPEG support code that configures or queries VCN 2.6.0 engines. Likely consumers include code paths for:

- VCN firmware/VCPU boot and scratch messaging through `regUVD_VCPU_*`, `regUVD_DRV_FW_MSG`, and `regUVD_FW_DRV_MSG_ACK`.
- JPEG decode and encode command/ring setup through `regUVD_JPEG_*`, `regJPEG_DEC_*`, and JPEG RBC/JRBC registers.
- LMI memory aperture programming through the many `regUVD_LMI_*_64BIT_BAR_LOW/HIGH` pairs.
- Ring-buffer setup and scheduling through `regUVD_RB_*`, `regUVD_OUT_RB_*`, `regUVD_RBC_*`, and `regUVD_RB_ARB_CTRL`.
- Interrupt enable/status/acknowledge handling through `regUVD_*INT*`, `regUVD_MASTINT_EN`, and related system interrupt macros.
- Power-gating, reset, clock, and status paths through registers such as `regUVD_POWER_STATUS`, `regUVD_SOFT_RESET`, `regUVD_STATUS`, and clock-gating controls.

The address block and base-index pairing is the key integration contract: a correct register name with an incorrect base index would direct accesses to the wrong MMIO region.

## Risks

- Offset drift: if this generated map does not match the actual VCN 2.6.0 silicon or firmware expectation, the driver may read or write the wrong hardware register.
- Base-index misuse: consumers must use the offset with the paired `_BASE_IDX`; manually combining offsets with a different base can silently corrupt unrelated block state.
- Macro namespace collisions: this header uses broad `regUVD_*` and `regJPEG_*` names. Mixing multiple ASIC register headers in one translation unit without the intended include pattern can cause redefinition problems or accidentally select the wrong generation.
- No type safety: register names are integer macros, so the compiler cannot distinguish an offset from a size, pointer, bit mask, or register value.
- Generated-file maintenance: manual edits are easy to lose if the register headers are regenerated, and subtle numeric changes are hard to review without generator provenance or hardware validation.

## Test and Build Signals

Useful validation signals are compile-time and hardware-facing rather than unit-test oriented:

- A kernel or module build that includes VCN 2.6.0 AMDGPU code verifies that the macros are syntactically valid and that expected register symbols exist.
- Preprocessor or static-analysis checks can flag missing paired `_BASE_IDX` macros, duplicate definitions, or inconsistent macro naming.
- Driver smoke tests on matching AMD hardware can validate firmware boot, JPEG decode/encode ring setup, interrupt delivery, power/reset paths, and ring pointer movement.
- Runtime failures likely present as VCN firmware boot timeouts, stuck ring buffers, JPEG decode/encode hangs, interrupt storms, or invalid register reads rather than direct failures in this header.
