# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h

## Purpose

This header is a compile-time register offset map for the AMDGPU MMHUB 1.0 block. It does not implement behavior; it names MMHUB memory-mapped registers and assigns each register a numeric offset plus a companion `_BASE_IDX` macro. Driver code can include this file to refer to hardware registers by symbolic names instead of hard-coded addresses.

The file is organized by generated address-block comments. The visible blocks cover DAGB read/write clients, MMEA address/arbiter registers, power/control registers, L1 TLB status and performance registers, UTCL2/ATC L2 registers, VM L2 control and fault registers, VM context and invalidate-engine registers, shared VM aperture registers, virtualization-function offsets, ATS controls, XGMI local-frame-buffer controls, and performance counter registers.

## Important APIs and Data Structures

There are no C functions, structs, enums, or runtime APIs. The public interface is a large set of preprocessor macros.

Important macro patterns:

- Header guard: `_mmhub_1_0_OFFSET_HEADER`.
- Register offset macros such as `mmDAGB0_RDCLI0`, `mmPCTL_MISC`, `mmVM_L2_CNTL`, `mmVM_CONTEXT0_CNTL`, `mmVM_INVALIDATE_ENG0_REQ`, `mmMC_VM_FB_LOCATION_BASE`, and `mmATC_L2_PERFCOUNTER0_CFG`.
- Companion base-index macros such as `mmDAGB0_RDCLI0_BASE_IDX`; these are consistently `0` for the register definitions in this file.
- Stand-alone bit-position helper constants: `VMC_TAP_PDE_REQUEST_SNOOP_OFFSET`, `VMC_TAP_PTE_REQUEST_SNOOP_OFFSET`, `CONTEXT0_CNTL_ENABLE_OFFSET`, and `CONTEXT0_CNTL_PAGE_TABLE_DEPTH_OFFSET`.

The file contains 1,913 `#define` directives. Excluding the header guard and bit-position helpers, it provides 954 `_BASE_IDX` entries and 954 named register-offset entries. All listed MMIO base indices are `0`, so the offset value is the part that distinguishes individual registers within the MMHUB 1.0 register space.

## Control Flow

There is no executable control flow. The only preprocessing flow is the include guard, which prevents duplicate macro definitions during compilation.

The practical use flow is:

1. A MMHUB 1.0 implementation source or another register header includes this file.
2. The C preprocessor expands register names into numeric offsets and base indices.
3. Register access helpers elsewhere in the driver combine those constants with the appropriate register base to perform MMIO reads, writes, polling, initialization, fault handling, or debug/performance-counter access.

## Dependencies

This header has no `#include` dependencies and does not depend on local types. It depends on consumers knowing the AMDGPU register-access conventions that interpret `mm...` offsets and `..._BASE_IDX` values.

The address-block comments provide hardware layout context:

- `mmhub_dagbdec` at base address `0x68000`.
- `mmhub_ea_mmeadec` at base address `0x68400`.
- `mmhub_pctldec` at base address `0x68e00`.
- `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, and `mmhub_l1tlb_vml1prdec` around base address `0x69600`.
- `mmhub_utcl2_atcl2dec`, VM L2 PF/VC/PL/PR decoder blocks, and shared VM decoder blocks from `0x69900` through `0x6a120`.

Because the file is pure macros, dependency failures show up as compile-time undefined-symbol errors in consumers or as hardware misprogramming if a numeric offset does not match the target ASIC.

## Integration Points

The file integrates with the AMDGPU MMHUB 1.0 register-definition family. It is expected to pair with related headers that define bit masks, shifts, and field encodings for the same register names. Consumers generally use this offset header when programming:

- DAGB client routing, virtual-channel controls, credits, pending-status registers, and DAGB performance counters for `DAGB0` and `DAGB1`.
- MMEA DRAM/IO priority, address normalization, address decode, hashing, SDP arbitration, error-detection, and clock-control registers for `MMEA0` and `MMEA1`.
- Power-control and state-save register access through `PCTL` and `PCTL0` through `PCTL2`.
- L1 TLB status/performance counters and stand-alone walker context registers.
- ATC L2, VM L2, protection-fault, dummy-page-fault, invalidate-engine, context page-table, aperture, and ATS control registers.
- Shared aperture and virtualization-related registers such as `mmMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `mmVM_PCIE_ATS_CNTL_VF_0` through `VF_15`, and shared system/local memory aperture registers.

The duplicated `mmhub_utcl2_vmsharedpfdec` address-block comment near the end extends the same shared PF decoder region with `mmMC_VM_XGMI_LFB_CNTL` and `mmMC_VM_XGMI_LFB_SIZE`, so consumers should treat those as part of the same logical register block rather than as a new independent decoder.

## Risks

The main risk is register-map drift: a wrong offset silently targets the wrong hardware register and can break GPU memory translation, VM invalidation, power management, fault reporting, or performance-counter reads. Since all macros are constants, the compiler cannot validate the semantic correctness of the hardware map.

The file also has dense repeated macro families. Copy/paste or generation errors are hard to spot manually, especially in sequences such as VM contexts 0-15, invalidate engines 0-17, VF-specific offsets 0-15, and paired low/high 32-bit page-table address registers. The late `MMEA` aliases for `mmMMEA0_EDC_CNT_VG20`, `mmMMEA0_EDC_CNT2_VG20`, `mmMMEA1_EDC_CNT_VG20`, and `mmMMEA1_EDC_CNT2_VG20` intentionally overlap numeric offsets with existing DSM-related names, so consumers need the correct ASIC-generation naming context.

The four stand-alone bit-position constants do not follow the `mm...`/`_BASE_IDX` pairing pattern. Any parser or generator that assumes every macro is a register offset plus a base-index companion must handle these exceptions.

## Test and Build Signals

There are no unit tests local to this header. Useful validation signals are compile-time and integration-level:

- A kernel or AMDGPU build that includes MMHUB 1.0 support should compile without duplicate macro or undefined register-name errors.
- Static checks can verify that each `mm...` register offset has a matching `_BASE_IDX` companion, while allowing the header guard and the stand-alone bit-position constants as exceptions.
- Hardware or emulator testing should exercise MMHUB VM setup, TLB invalidation, protection-fault reporting, aperture configuration, ATS configuration, power transitions, and performance-counter reads on MMHUB 1.0 ASICs.
- Register-generation audits should compare the address-block comments and numeric offsets against the authoritative AMD register database for MMHUB 1.0, especially around dense context/invalidate/VF ranges and the VG20-specific MMEA aliases.
