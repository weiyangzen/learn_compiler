# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h

## Purpose
This header is a generated-style register offset map for AMD VCN 2.5 hardware in the Linux AMDGPU DRM driver. It gives C preprocessor names to memory-mapped VCN, UVD, JPEG, JRBC, JMI, LMI, power-gating, clock-gating, command-ring, firmware, and RAS register offsets so driver code can access hardware registers symbolically instead of embedding numeric offsets.

The file contains only constants. It does not implement logic, allocate state, or define callable APIs.

## Important APIs/Data Structures
- Include guard: `_vcn_2_5_OFFSET_HEADER`.
- Register offset macros: `mm...` names such as `mmUVD_JPEG_CNTL`, `mmUVD_STATUS`, `mmUVD_RB_BASE_LO`, `mmUVD_LMI_CTRL`, and `mmVCN_RAS_CNTL`.
- Register-base selector macros: every register offset has a matching `..._BASE_IDX` macro. Values are `0` for the lower VCN/JPEG address blocks beginning around `0x1e000` and `1` for later blocks beginning around `0x1f800`.
- Address-block comments group the constants by hardware region. The file covers 17 named blocks: `uvd0_mmsch_dec`, `uvd0_jpegnpdec`, `uvd0_uvd_jpeg_enc_dec`, `uvd0_uvd_jpeg_enc_sclk_dec`, `uvd0_uvd_jrbc_dec`, `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_jmi_dec`, `uvd0_uvd_jpeg_common_dec`, `uvd0_uvd_jpeg_common_sclk_dec`, `uvd0_uvd_pg_dec`, `uvd0_uvddec`, `uvd0_ecpudec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_rbcdec`, `uvd0_uvdgendec`, `uvd0_lmi_adpdec`, and `uvd0_uvdnpdec`.
- Late compatibility additions mark `VCN 2_6_0 regs` and `JPEG 2_6_0 regs` for RAS status/control registers.

## Control Flow
There is no runtime control flow in this file. Its effective flow is compile-time substitution:

1. A VCN-related C source includes this offset header, usually together with corresponding mask/shift headers and AMDGPU register-access helpers.
2. The source passes an `mm...` offset and its associated `..._BASE_IDX` into register read/write macros or helpers.
3. The AMDGPU register-access layer combines the base index with the ASIC's register base table and the offset value to address the correct MMIO register.

The ordering of definitions follows the hardware address map rather than a software execution path.

## Dependencies
- The header has no `#include` dependencies and depends only on the C preprocessor.
- Consumers depend on the naming convention used across AMDGPU ASIC register headers: `mmREGISTER_NAME` for offsets and `mmREGISTER_NAME_BASE_IDX` for the register base segment.
- The constants are meaningful only when used with AMDGPU register access infrastructure and the matching VCN 2.5 register field definitions from adjacent generated headers.

## Integration Points
- Integrated with AMDGPU VCN/JPEG driver code that initializes, resets, powers, clocks, rings, interrupts, firmware interfaces, memory bars, VMID routing, and RAS handling for VCN 2.5-era hardware.
- JPEG decode/encode integration points include JPEG control, ring-buffer, interrupt, tiling, pitch, GPCOM, soft-reset, preemption, and clock-gating registers.
- Main UVD/VCN integration points include status, soft reset, clock gating, VCPU command/data mailboxes, interrupt routing, job completion, context IDs, ring buffers, scratch registers, firmware cache ranges, microcode address ranges, RBC command rings, semaphores, and engine control.
- Memory interface integration points include JMI/LMI VMID configuration, 64-bit BAR low/high pairs, cache-bar ranges, memory arbitration, latency counters, performance counters, urgent controls, and memory-controller credits.
- Power and reliability integration points include power-gating FSM registers, dynamic power-gating local-memory aperture registers, harvesting status, page-fault status, and RAS status/control definitions.

## Risks
- Numeric offset mistakes can silently send MMIO reads/writes to the wrong register, causing hangs, failed firmware boot, broken media decode/encode, interrupt loss, memory corruption, or power-management regressions.
- `..._BASE_IDX` values are as important as offsets. A correct offset with the wrong base index can target the wrong register segment.
- The file is generated-style data. Manual edits risk diverging from AMD hardware specifications or from companion mask/shift headers.
- Some names are reused conceptually across decode, encode, JPEG, JRBC, RBC, and LMI paths; callers must choose the macro for the correct engine and address block.
- The appended VCN/JPEG 2.6.0 RAS constants in a VCN 2.5 offset header are a compatibility signal and should be treated carefully by any tooling that assumes one ASIC version per file.

## Test/Build Signals
- Build signal: any typo in a macro used by C sources fails compilation, but an incorrect numeric value generally remains a runtime hardware issue.
- Structural signal: the file has paired offset and `_BASE_IDX` definitions for 454 registers, making pair completeness a useful generated-header sanity check.
- Runtime validation comes from AMDGPU VCN bring-up paths: firmware load, ring tests, JPEG decode/encode tests, interrupt handling, power-gating transitions, reset paths, and RAS status reporting.
- No file-local unit tests are present or expected because this header is a hardware register map.
