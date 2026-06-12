# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h

## Purpose

`vcn_5_0_0_offset.h` is an AMDGPU VCN 5.0.0 register-offset map. It gives symbolic names to memory-mapped video decode, JPEG, scheduler, memory-interface, power-gating, and indirect-register offsets for the VCN hardware block. The file contains no executable logic; its purpose is to make driver code use stable macro names such as `regUVD_TOP_CTRL`, `regUVD_RB_BASE_LO`, `regJPEG_SYS_INT_STATUS`, and `ixUVD_LMI_CRC0` instead of hard-coded numeric offsets.

The header is guarded by `_vcn_5_0_0_OFFSET_HEADER` and carries an AMD copyright/MIT-style permission notice. Comments divide the macro table into address blocks, each with a hardware block name and base address.

## Important APIs/Data Structures

The only API surface is the preprocessor macro set:

- `reg*` macros define direct MMIO register offsets. Each direct register is paired with a `<name>_BASE_IDX` macro; in this file these base-index values are consistently `1`.
- `ix*` macros define indirect-register indices for indexed spaces such as `uvdctxind` and `lmi_adp_indirect`. These do not have `_BASE_IDX` companions in this file.
- Several symbolic names intentionally alias the same offset, for example multiple SUVD clock-gating unit names map to `0x0104`, `0x0105`, or `0x0106`; `regVCN_MES_INTR_ROUTINE_START` aliases `regVCN_MES_MTVEC_LO`, and the `_HI` variants alias as well.

The direct register families include:

- UVD/VCN decode control, clock gating, interrupts, firmware messaging, ring buffers, scratch registers, status, reset, and command registers in `uvd_uvddec`.
- VCPU cache, non-cache, control, trace, and indirect access registers in `uvd_ecpudec`.
- LMI/ADP 64-bit BAR, VMID, latency, urgent, swap, prefetch, and perf-monitor registers in `uvd_lmi_adpdec`.
- JPEG control, ring, output buffer, interrupt, tier, JRBC, JMI, memcheck, and clock-gating registers across several JPEG address blocks.
- Power-gating, dynamic power-gating, scratch, feature, RAS, doorbell, ring-pointer, and address-config registers in `uvd_uvd_pg_dec`.
- MMSCH/UMSCH scheduler and VCN MES register families, including ring state, interrupts, scratch, CSR-like state, aperture, and local instruction/data mapping registers.
- Indirect context and LMI ADP indices such as `ixUVD_SW_SCRATCH_00` through `ixUVD_SW_SCRATCH_15`, CRC indices, and memcheck interrupt indices.

## Control Flow

There is no runtime control flow in this header. Inclusion control is limited to a conventional `#ifndef`/`#define`/`#endif` include guard.

The effective use flow is compile-time substitution:

1. A VCN 5.0.0 implementation source includes this header, usually with related mask/shift headers.
2. Driver code passes `reg*` offsets and `_BASE_IDX` selectors to AMDGPU register access helpers.
3. For indirect spaces, driver code writes an index register and then accesses the paired data register using the `ix*` constants as selector values.

Because these macros describe hardware ABI positions, order in the file is documentation-oriented rather than behavior-oriented. The address-block comments show how the offsets are grouped by hardware register aperture.

## Dependencies

This header has no C includes and declares no types, functions, or variables. Its practical dependencies are external:

- The AMDGPU register access layer that knows how to combine a register offset and base index into an MMIO address for the active device instance.
- Related VCN 5.0.0 headers, especially mask/shift definitions, which define individual bit fields for the offsets listed here.
- Hardware documentation or generated register databases that define the address blocks and numeric offsets.
- C preprocessor semantics; all consumers depend on macro expansion, so names are globally visible within any translation unit that includes the file.

The address-block comments identify these source register spaces: `uvd_uvddec`, `uvd_vcn_cdefe_cdefe_broadcast_dec0`, `uvd_ecpudec`, `uvd_lmi_adpdec`, `uvd_uvd_jpeg0_jpegnpdec`, `uvd_uvd_jpeg_sclk0_jpegnpsclkdec`, `uvd_uvd_jrbc0_uvd_jrbc_dec`, `uvd_uvd_jmi0_uvd_jmi_dec`, `uvd_uvd_jmi_common_dec`, `uvd_uvd_jpeg_common_dec`, `uvd_uvd_jpeg_common_sclk_dec`, `uvd_uvd_pg_dec`, `uvd_mmsch_dec`, `uvd_vcn_umsch_dec`, `uvd_vcn_cprs64dec`, `uvd_vcn_hypdec`, `uvd_slmi_adpdec`, `uvdctxind`, and `lmi_adp_indirect`.

## Integration Points

The file integrates with the AMD DRM driver at the register-definition boundary. VCN 5.0.0 initialization, firmware boot, ring setup, interrupt handling, clock/power management, JPEG operation, scheduler setup, reset, RAS reporting, and memory-interface programming can all reference these constants to address the correct hardware registers.

Important integration patterns implied by the macro families:

- Ring-buffer setup uses base, size, read-pointer, write-pointer, and doorbell registers such as `regUVD_RB_BASE_LO`, `regUVD_RB_SIZE`, `regUVD_RB_RPTR`, `regUVD_RB_WPTR`, and `regVCN_RB*_DB_CTRL`.
- Firmware and microcontroller paths use `regUVD_GPCOM_*`, `regUVD_VCPU_*`, `regUVD_DRV_FW_MSG`, and `regUVD_FW_DRV_MSG_ACK`.
- Interrupt handlers and setup code use UVD, JPEG, JRBC, UMSCH, and memcheck interrupt enable/status/ack register groups.
- Power and clock management code uses `*_CGC_*`, `regUVD_POWER_STATUS`, `regUVD_DPG_*`, `regUVD_SOFT_RESET*`, and JPEG clock-gating registers.
- Memory programming uses LMI 64-bit BAR low/high pairs and VMID registers. Consumers must write low/high halves coherently and use the matching VMID/address-space control registers.
- Indexed access users combine direct index/data registers such as `regUVD_CTX_INDEX`/`regUVD_CTX_DATA` or `regUVD_LMI_ADP_IND_INDEX`/`regUVD_LMI_ADP_IND_DATA` with the `ix*` constants at the end of the file.

## Risks

- Numeric offset mistakes are high impact: a wrong offset can program the wrong hardware register, causing hangs, decode failures, interrupt storms, data corruption, or power-management failures.
- Alias macros are intentional but easy to misread. A consumer must not assume one symbolic register name always means a unique numeric address.
- `_BASE_IDX` values are part of the access contract. If a future ASIC instance uses a different base-index scheme, copying these macros into another generation would silently misaddress registers.
- Low/high 64-bit BAR pairs need consistent ordering and value splitting. Partial updates can point hardware engines at invalid memory.
- The file does not encode bit masks, access permissions, reset values, or sequencing rules. Correct behavior depends on consumers pairing these offsets with the right mask/shift definitions and hardware-programming sequence.
- Since this is a generated-style header, manual edits risk diverging from AMD's authoritative register database and from sibling mask/shift headers.

## Test/Build Signals

There are no standalone unit tests for this header and no runtime behavior to execute. Useful validation signals are compile- and integration-oriented:

- Kernel or module builds that include VCN 5.0.0 code should fail quickly on missing or renamed macros.
- Warnings about macro redefinition would indicate an include-order or generated-header conflict.
- Hardware smoke tests on VCN 5.0.0 devices should cover firmware boot, ring submission, decode, JPEG paths, interrupt delivery, reset, and suspend/resume because those paths exercise the register groups defined here.
- Static checks can verify the header is self-contained, has a balanced include guard, and preserves expected macro pairs for direct registers.
- Diffing against an authoritative generated register source is the strongest regression signal for the numeric offsets themselves.
