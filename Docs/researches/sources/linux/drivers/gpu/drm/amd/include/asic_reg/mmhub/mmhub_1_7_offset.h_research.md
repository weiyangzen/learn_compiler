# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3f32e216314d_0001: lines 1-2458
- chunk_f4d443116a3f_0002: lines 2459-4936
- chunk_c6a4e73add7d_0003: lines 4937-5125

## Synthesized Findings

### chunk_3f32e216314d_0001 lines 1-2458

# Chunk Research: chunk_3f32e216314d_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 1-2458

## Scope

This chunk is the opening slice of the generated AMD MMHUB 1.7 register-offset header. It contains the AMD MIT-style license, opens the `_mmhub_1_7_OFFSET_HEADER` include guard, and defines C preprocessor constants for early MMHUB register offsets plus their `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or local storage. The visible address blocks are six DAGB decoder blocks and the first two MMEA address-decoder blocks:

- `mmhub_dagb_dagbdec0`, base address comment `0x68000`, macros `regDAGB0_*`, offsets `0x0000` through `0x007f`.
- `mmhub_dagb_dagbdec1`, base address comment `0x68200`, macros `regDAGB1_*`, offsets `0x0080` through `0x00ff`.
- `mmhub_dagb_dagbdec2`, base address comment `0x68400`, macros `regDAGB2_*`, offsets `0x0100` through `0x017f`.
- `mmhub_dagb_dagbdec3`, base address comment `0x68600`, macros `regDAGB3_*`, offsets `0x0180` through `0x01ff`.
- `mmhub_dagb_dagbdec4`, base address comment `0x68800`, macros `regDAGB4_*`, offsets `0x0200` through `0x027f`.
- `mmhub_dagb_dagbdec5`, base address comment `0x68a00`, macros `regDAGB5_*`, offsets `0x0280` through `0x02ff`.
- `mmhub_ea_mmeadec0`, base address comment `0x68c00`, macros `regMMEA0_*`, offsets beginning at `0x0300`.
- `mmhub_ea_mmeadec1`, base address comment `0x69100`, macros `regMMEA1_*`, offsets beginning at `0x0440`; the requested chunk ends inside this block.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `reg<MMHUB_REGISTER>` and `reg<MMHUB_REGISTER>_BASE_IDX`.
- Offset constants hold register indices used by AMDGPU SOC15 register access macros. Examples visible in this chunk include `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE 0x005e`, `regDAGB1_CNTL_MISC2 0x00ea`, `regDAGB5_PERFCOUNTER_RSLT_CNTL 0x02fa`, `regMMEA0_ADDRDEC_SELECT 0x0413`, and `regMMEA1_EDC_CNT3 0x0554`.
- Every visible `*_BASE_IDX` macro in lines 1-2458 has value `0`. The base-index value selects the MMHUB segment table entry when consumers build an absolute MMIO address.
- The chunk contains 2,401 register-related macro definitions: 1,201 offset macros and 1,200 `*_BASE_IDX` macros. The one-pair difference is caused by the line-range boundary: `regMMEA1_EDC_CNT3` appears at line 2458 and its `regMMEA1_EDC_CNT3_BASE_IDX` partner is on the next line outside the chunk.
- The include guard contributes one additional non-register `#define`, `_mmhub_1_7_OFFSET_HEADER`.

The DAGB instance shape is highly regular. Each visible `regDAGB<N>_*` block defines read-client routing/status registers (`RDCLI0` through `RDCLI15`, pending states, TLB/OARB/OSD signals), read path controls (`RD_CNTL`, `RD_GMI_CNTL`, address/output burst and lazy timers, VC controls, TLB and return-credit controls), write-client routing/status registers (`WRCLI0` through `WRCLI15`, pending states, DBUS pending states), write path controls (`WR_CNTL`, `WR_GMI_CNTL`, address/data burst and lazy timers, VC controls, TLB/data/misc credits, OSD and atomic FIFO credits), GPU snoop override registers, fatal-error control/status registers, FIFO/credit status, performance counters, an L1TLB register read/write window, and reserve slots.

The MMEA blocks define memory/address-decoder and arbitration registers. Visible `regMMEA0_*` and `regMMEA1_*` families include DRAM/GMI/IO client-to-group mapping, group-to-VC mapping, lazy and CAM controls, page/group burst controls, priority age/queuing/fixed/urgency and quantum registers, urgency masking, address normalization base/limit/offset and mega-base/mega-limit registers, DRAM/GMI hole and non-power-of-two channel controls, address-decoder bank/misc/harvest controls, address-decoder chip-select base/mask/config/selector/column/rank-map tables for decoders 0-2, global normalization controls, SDP arbitration/priority/credit/reserve registers, latency sampling, performance counters, EDC counters and mode, DSM controls, clock-gating control, error status, `MISC`/`MISC2`, and `ADDRDEC_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect: C files include this header and pass the symbolic offsets to SOC15 register access helpers.

The typical consumer flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` and the matching `mmhub/mmhub_1_7_sh_mask.h`.
2. Code reads or writes registers through macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
3. For repeated instances, consumer code may calculate a register stride from two generated offsets. In `mmhub_v1_7_init_snoop_override_regs`, the DAGB stride is computed as `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and then used as an offset multiplier for multiple DAGB instances.
4. Field-setting and mask macros from the paired sh/mask header are applied to values read from these offsets before writing them back.

Because this header is compile-time data, a wrong macro value changes later driver behavior by redirecting an MMIO access, not by changing local branch structure.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe hardware register state that consumers may read or modify during MMHUB initialization, clock-gating management, memory hub setup, error handling, performance monitoring, snoop override setup, and address-decoder programming.
- DAGB registers affect request routing and pending status for MMHUB read/write clients, virtual channel controls, TLB/data/return credits, snoop override behavior, fatal-error reporting, FIFO fullness/emptiness, and performance counter configuration.
- MMEA registers affect DRAM/GMI/IO request grouping, virtual channel selection, arbitration priority, urgency masking, address normalization, address decode layout, chip-select/rank/column selection, SDP arbitration and credits, EDC/DSM status, and clock/error controls.
- The repeated DAGB blocks encode instance state through offset stride. Consumers that derive instance addresses from `DAGB1 - DAGB0` depend on these offsets staying regularly spaced.
- The paired offset/`*_BASE_IDX` macros are part of the address calculation contract. In this chunk, the segment selector is uniformly `0`, but consumers still require the individual `*_BASE_IDX` names for generated access patterns and token-pasting compatibility.

## Dependencies

- Direct in-tree consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header and the paired `mmhub_1_7_sh_mask.h`.
- Matching field definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`; this offset header does not define bit shifts, masks, or field semantics.
- Register access depends on AMDGPU SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, offset variants, and `SOC15_REG_OFFSET`.
- The MMHUB base address and segment mapping are not defined in this chunk. The `*_BASE_IDX` values are only useful when combined with SOC15 IP base data for the active ASIC instance.
- Related generated MMHUB headers, such as `mmhub_1_0_offset.h` and later MMHUB version headers, provide similar but not interchangeable register maps. The visible `mmhub_1_7` offsets are an ASIC contract and should not be inferred from another version.

## Risks And Invariants

- Exact register-map fidelity is the main invariant. Changing one offset or base index can compile successfully while causing the driver to read or write the wrong MMHUB register.
- Macro names are API. Consumers use symbolic names directly, and some generated access patterns require the exact `reg...` plus `reg..._BASE_IDX` pair.
- Offset/`*_BASE_IDX` pairs must remain adjacent and complete across the whole file. This chunk alone appears to have one unmatched offset only because the requested line range ends at `regMMEA1_EDC_CNT3`.
- DAGB instance spacing is consumed as data. `mmhub_v1_7.c` computes a distance between `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE` and `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE`; disturbing the regular DAGB block layout would break multi-instance programming.
- Reserved offsets and visible gaps in the MMEA ranges should not be compacted. Gaps such as the missing offset between `ADDRNORM_MEGALIMIT_ADDR1` and `ADDRNORMDRAM_HOLE_CNTL`, and later jumps to harvest/global/mega-control ranges, reflect the hardware map.
- Duplicate register-family shapes across instances are intentional. A review tool should compare both name prefix and numeric offset stride instead of flagging repeated suffixes as duplication.
- Since every visible base index is `0`, a bulk edit could accidentally look harmless while changing the SOC15 segment selector for many registers. Base-index constants need the same generated-source discipline as offsets.
- The include guard is opened here but not closed within the chunk, so lines 1-2458 are not a standalone compilable header fragment.

## Unresolved Cross-Chunk References

- The `regMMEA1_EDC_CNT3_BASE_IDX` line, `regMMEA1_MISC_AON`, the `mmhub_ea_mmeadec2` block, later MMHUB register blocks, and the closing `#endif` are outside this chunk.
- The paired `mmhub_1_7_sh_mask.h` field masks are outside this chunk; bit-level meanings for `CNTL_MISC2`, snoop override fields, address decoder fields, EDC/DSM fields, and priority controls cannot be verified from offsets alone.
- Absolute MMIO addresses require SOC15/MMHUB base-table definitions and active instance selection, neither of which is present in this offset header.
- Runtime policy for which visible registers are touched is determined by `mmhub_v1_7.c` and related AMDGPU initialization, VM, clock-gating, SR-IOV, and fault-handling code outside this chunk.
- The generator or authoritative hardware register database for MMHUB 1.7 is not visible here, so the reason for reserved ranges, gaps, and block-specific omissions remains external.


### chunk_f4d443116a3f_0002 lines 2459-4936

# Chunk Research: chunk_f4d443116a3f_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 2459-4936

## Scope

This chunk is a generated-style AMDGPU MMHUB 1.7 register offset header segment. It contains only preprocessor constants: 1,203 register offset macros and 1,203 matching `_BASE_IDX` macros, for 2,406 `#define` lines total. There are no C functions, structs, conditionals, loops, or include directives in this range.

The chunk begins with the final two definitions for the preceding `regMMEA1` block, `regMMEA1_EDC_CNT3_BASE_IDX` and `regMMEA1_MISC_AON`, then defines the full `MMEA2` through `MMEA5` register groups, several L1/L2 TLB and performance-counter register groups, and most of the `VM_CONTEXT*` register ranges for the `mmhub_utcl2_vml2vcdec` address block. The chunk ends in the middle of the context page-table end-address sequence at `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32`.

## APIs and Exposed Constants

The public API of this chunk is the macro namespace consumed by AMDGPU register-access code:

- `regMMEA2_*`, `regMMEA3_*`, `regMMEA4_*`, `regMMEA5_*`: offset constants for MMHUB EA memory/DRAM/GMI/IO arbitration, address normalization, address decode, SDP, DSM, performance counters, latency sampling, EDC, error status, misc, and always-on misc registers.
- `regMC_VM_MX_L1_*`: L1 TLB status and L1 performance counter configuration/result offsets.
- `regPCTL0_*`: PCTL control and per-slice configuration/status offsets.
- `regATC_L2_*`: ATC L2 control, debug, credit, status, hit/miss counters, address decode, and performance-counter offsets.
- `regL2TLB_*`, `regUTC_GPUVA_*`: UTCL2 L2 TLB status/performance-counter offsets plus GPUVA VMID translation-assist request/response registers.
- `regVM_L2_*`, `regVML2_*`, `regUTCL2_*`: VM L2 control/status/protection, bank select, fault default address, walker/ECC status, and EDC configuration offsets.
- `regVM_CONTEXT*_CNTL`, `regVM_CONTEXT*_PAGE_TABLE_*`: VM context control and page-table base/start/end address offsets for context indices 0-15, with the final end-address entries continuing into the next chunk.

Every register macro has a paired `<macro>_BASE_IDX` definition with value `0`. Consumers normally combine the offset macro with AMDGPU register access helpers that expect an offset and sometimes a base-index selector.

## Address Blocks

Visible address block comments divide the constants into hardware register regions:

- `mmhub_ea_mmeadec2`, base address `0x69600`, lines 2464-2898: 217 `regMMEA2_*` offsets from `0x0580` through `0x0695`.
- `mmhub_ea_mmeadec3`, base address `0x69b00`, lines 2902-3336: 217 `regMMEA3_*` offsets from `0x06c0` through `0x07d5`.
- `mmhub_ea_mmeadec4`, base address `0x6a000`, lines 3340-3774: 217 `regMMEA4_*` offsets from `0x0800` through `0x0915`.
- `mmhub_ea_mmeadec5`, base address `0x6a500`, lines 3778-4212: 217 `regMMEA5_*` offsets from `0x0940` through `0x0a55`.
- `mmhub_l1tlb_vml1dec`, base address `0x6ac00`, lines 4216-4232: eight L1 TLB status offsets.
- `mmhub_l1tlb_vml1pldec`, base address `0x6ac80`, lines 4236-4246: L1 performance-counter configuration/result-control offsets.
- `mmhub_l1tlb_vml1prdec`, base address `0x6acc0`, lines 4250-4254: L1 performance-counter low/high result offsets.
- `mmhub_pctldec0`, base address `0x6aa00`, lines 4258-4320: PCTL global and slice registers.
- `mmhub_utcl2_atcl2dec`, base address `0x6ad00`, lines 4324-4364: ATC L2 control/status/debug/counting registers.
- `mmhub_utcl2_atcl2pfcntldec`, base address `0x6b4d0`, lines 4368-4374: ATC L2 performance-counter configuration/result-control offsets.
- `mmhub_utcl2_atcl2pfcntrdec`, base address `0x6b4c0`, lines 4378-4382: ATC L2 performance-counter low/high result offsets.
- `mmhub_utcl2_l2tlbdec`, base address `0x6b580`, lines 4386-4396: L2 TLB status and GPUVA translation-assist offsets.
- `mmhub_utcl2_l2tlbpldec`, base address `0x6b5a0`, lines 4400-4410: L2 TLB performance-counter configuration/result-control offsets.
- `mmhub_utcl2_l2tlbprdec`, base address `0x6b5c0`, lines 4414-4418: L2 TLB performance-counter low/high result offsets.
- `mmhub_utcl2_vml2pfdec`, base address `0x6ae00`, lines 4422-4502: VM L2 control/protection/status/fault/ECC/EDC offsets.
- `mmhub_utcl2_vml2pldec`, base address `0x6b500`, lines 4506-4524: VM L2 performance-counter configuration/result-control offsets.
- `mmhub_utcl2_vml2prdec`, base address `0x6b540`, lines 4528-4532: VM L2 performance-counter low/high result offsets.
- `mmhub_utcl2_vml2vcdec`, base address `0x6af00`, lines 4536-4936: VM context control and page-table address offsets, incomplete at the chunk end.

## Control Flow and State

There is no runtime control flow in this chunk. All behavior is indirect: drivers include this header, select a macro, and use the numeric offset to read or write hardware state.

The represented state is MMHUB hardware state:

- MMEA2-5 arbitration and QoS state for DRAM, GMI, and IO clients.
- MMEA2-5 address normalization/decode state, including chip-select and secondary-chip-select mappings.
- MMEA2-5 SDP/DSM control, reservation, priority, credit, perf-counter, latency, error, and EDC state.
- L1 and L2 TLB status and performance-counter state.
- ATC L2 control, debug, status, and fault-observation state.
- VM L2 control/protection/fault/ECC state.
- VM context enable/control and page-table base/start/end address state.

The `_BASE_IDX` constants are all `0`, so this slice does not expose multiple register base index banks.

## Dependencies

This header segment depends on external consumers to provide:

- MMIO/register access helpers that understand AMDGPU register offsets and base indices.
- Bitfield mask/shift headers for interpreting individual register contents. This file only names offsets; it does not define fields.
- The surrounding chunks of the same header for complete address-block continuity, especially the prior `MMEA1` definitions and the remaining `VM_CONTEXT14/15_PAGE_TABLE_END_ADDR_*` macros.
- Generated register naming conventions from AMD ASIC register descriptions. The repeated MMEA2-5 patterns imply that consumers may derive related register names by hardware instance, but C code still sees independent macro names.

## Risks

- The chunk boundary splits logical register families. Line 2459 starts inside the `MMEA1` block, and line 4936 stops inside the VM context end-address table. Any merged per-file analysis must join adjacent chunks before judging family completeness.
- Offsets are hardware ABI constants. A wrong value, duplicate, or missing paired `_BASE_IDX` macro would compile cleanly but route MMIO operations to the wrong hardware register.
- The MMEA2-5 blocks are highly repetitive but not safely interchangeable by text substitution alone. Some address values have gaps, such as address-normalization/decode ranges, and generated omissions may be intentional.
- The register names encode hardware concepts but not access permissions, reset values, bit layouts, or sequencing requirements. Correct use depends on separate mask headers and driver logic.
- VM context ranges are index-sensitive. Misaligning `CONTEXTn` with the corresponding LO32/HI32 base/start/end address register would corrupt VM page-table programming.

## Unresolved Cross-Chunk References

- The preceding chunk owns most of the `regMMEA1_*` block. This chunk only includes `regMMEA1_EDC_CNT3_BASE_IDX`, `regMMEA1_MISC_AON`, and `regMMEA1_MISC_AON_BASE_IDX`, so `MMEA1` completeness cannot be assessed here.
- The next chunk owns the remainder of `mmhub_utcl2_vml2vcdec`, beginning after `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32`. The paired `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, the context 14 high word, and context 15 end-address entries are visible just outside this chunk.
- Field-level semantics for every offset are unresolved in this file and should be matched against the corresponding `mmhub_1_7_sh_mask.h` or related generated mask headers.
- Runtime users of these constants are not visible in this header chunk; searches in AMDGPU MMHUB/VM code are needed to map which offsets are actively read or written during initialization, VM invalidation, fault handling, and performance-counter flows.


### chunk_c6a4e73add7d_0003 lines 4937-5125

# Chunk Research: chunk_c6a4e73add7d_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 4937-5125

## Scope

This chunk is the final slice of the generated AMD MMHUB 1.7 register-offset header. It finishes VM context page-table end-address definitions, defines the complete `mmhub_utcl2_vmsharedhvdec` block, defines the `mmhub_utcl2_vmsharedpfdec` block, starts and completes the visible `mmhub_utcl2_vmsharedvcdec` block, and closes the header guard with `#endif`.

There is no executable C code in this range. The exported surface is a set of preprocessor constants consumed by AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` in source files that include `mmhub/mmhub_1_7_offset.h`.

## APIs and Exports

- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_HI32`, `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32_BASE_IDX`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, and `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`: finish the register-offset exports for VM context 14 and 15 page-table end addresses. The first macro in this chunk is only the `_BASE_IDX` partner for an offset macro defined immediately before the chunk.
- `mmhub_utcl2_vmsharedhvdec` block, base address `0x6b380`: exports hypervisor/shared virtual-function registers. It includes `regMC_VM_FB_SIZE_OFFSET_VF0` through `regMC_VM_FB_SIZE_OFFSET_VF15`, four-entry MARC base/relocation/length low and high registers, `regVM_PCIE_ATS_CNTL`, `regVM_PCIE_ATS_CNTL_VF_0` through `regVM_PCIE_ATS_CNTL_VF_15`, `regMC_SHARED_ACTIVE_FCN_ID`, and `regMC_VM_XGMI_GPUIOV_ENABLE`. Every macro has a corresponding `_BASE_IDX` value of `0`.
- `mmhub_utcl2_vmsharedpfdec` block, base address `0x6b290`: exports physical-function/shared VM aperture and steering registers: `regMC_VM_FB_OFFSET`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_MSB`, `regMC_VM_STEERING`, `regMC_SHARED_VIRT_RESET_REQ`, `regMC_MEM_POWER_LS`, cacheable DRAM aperture start/end/control, APT control, local HBM aperture start/end/lock control, `regUTCL2_CGTT_CLK_CTRL`, XGMI LFB control/size, and `regMC_VM_HOST_MAPPING`.
- `mmhub_utcl2_vmsharedvcdec` block, base address `0x6b300`: exports visible client/common VM aperture registers used by the MMHUB setup path: `regMC_VM_FB_LOCATION_BASE`, `regMC_VM_FB_LOCATION_TOP`, `regMC_VM_AGP_TOP`, `regMC_VM_AGP_BOT`, `regMC_VM_AGP_BASE`, `regMC_VM_SYSTEM_APERTURE_LOW_ADDR`, `regMC_VM_SYSTEM_APERTURE_HIGH_ADDR`, and `regMC_VM_MX_L1_TLB_CNTL`, again with `_BASE_IDX` values of `0`.
- Header guard closure: line 5125 closes `_mmhub_1_7_OFFSET_HEADER`.

## Control Flow

This chunk has no runtime branches, calls, loops, or functions. Its control-flow effect is entirely at preprocessing time:

1. Including translation units receive numeric constants for MMHUB 1.7 register offsets.
2. Register access macros in the including C files combine these constants with SOC15 IP block information and instance/base-index metadata.
3. The final `#endif` terminates the include guard opened at the start of the file, preventing duplicate macro definitions on repeated inclusion.

The visible consumer pattern is linear MMHUB initialization code. For example, `amdgpu/mmhub_v1_7.c` includes this header, then uses `regMC_VM_FB_LOCATION_BASE`, `regMC_VM_FB_LOCATION_TOP`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, `regMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_MSB`, and `regMC_VM_MX_L1_TLB_CNTL` in frame-buffer, system-aperture, and TLB setup routines.

## State and Data Model

- The macros represent hardware register address state, not software-owned mutable state.
- The offset values are small register indices such as `0x0cab`, `0x0cc0`, and `0x0d1d`. They are not the literal MMIO byte addresses shown in the `base address` comments; the SOC15 register access layer interprets them relative to MMHUB IP block metadata.
- All `_BASE_IDX` macros in this chunk are `0`. This matters because similar register names in other IP headers may use a different base index, so consumers must include the ASIC/IP-specific offset header that matches the selected hardware block.
- The virtual-function register runs are ordered and contiguous: `regMC_VM_FB_SIZE_OFFSET_VF0`..`VF15` map to `0x0ce0`..`0x0cef`, and `regVM_PCIE_ATS_CNTL_VF_0`..`VF_15` map to `0x0d0c`..`0x0d1b`.
- The MARC register groups are four-wide and split by low/high halves: base low `0x0cf1`..`0x0cf4`, base high `0x0cf5`..`0x0cf8`, relocation low `0x0cf9`..`0x0cfc`, relocation high `0x0cfd`..`0x0d00`, length low `0x0d01`..`0x0d04`, and length high `0x0d05`..`0x0d08`.

## Dependencies

- This header depends on the include guard and license/header prologue from earlier lines in the same file.
- Runtime consumers depend on AMDGPU SOC15 register helpers from the driver, especially `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.
- Bitfield manipulation for registers exported here depends on the companion mask/header file `mmhub/mmhub_1_7_sh_mask.h`. For instance, `mmhub_v1_7.c` reads `regMC_VM_FB_LOCATION_BASE` and applies `MC_VM_FB_LOCATION_BASE__FB_BASE_MASK`, and it updates `regMC_VM_MX_L1_TLB_CNTL` through `REG_SET_FIELD`.
- The specific register meanings depend on MMHUB 1.7 hardware documentation and generated register databases. This chunk only supplies names, offsets, and base-index metadata.
- Comparable names appear in other ASIC register headers such as `mmhub_1_8_0_offset.h` and `gc_9_4_*_offset.h` with different offsets and sometimes different `_BASE_IDX` values, so include selection is part of the ABI contract.

## Risks and Edge Cases

- The chunk begins in the middle of a macro pair: `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32` is defined on line 4936, while its `_BASE_IDX` partner is line 4937. A chunk merge must preserve that cross-boundary pairing.
- Because this is a generated register header, hand edits are high risk. An incorrect offset can silently route MMIO reads or writes to the wrong hardware register.
- Reusing a register name from the wrong ASIC/IP header would compile but target the wrong offset or base index. The duplicated names across MMHUB and GC headers make include ordering and ASIC-version selection important.
- The virtual-function arrays are encoded as individually named macros rather than indexed arrays. Callers that derive offsets arithmetically must preserve the visible contiguity assumptions and should not assume every future ASIC keeps identical spacing.
- The PF, VF/hypervisor, and visible-client blocks are not sorted by increasing offset in the file. Code generators or auditors that assume monotonic offset order across address blocks may misclassify this final section.
- The close of the header guard is in this chunk. Dropping or duplicating it during generation, concatenation, or chunk merging would break includes for the entire file.

## Unresolved Cross-Chunk References

- Lines before this range define the opening include guard, earlier MMHUB address blocks, and most VM context page-table start/end register macros. This chunk cannot fully describe the VM context register set without chunks 1 and 2.
- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32` is defined at line 4936, immediately outside this chunk. Its `_BASE_IDX` partner is visible here, so the full export pair spans chunks 2 and 3.
- The generated source of truth for these offsets is not present in this chunk. Validating whether the offset numbers match silicon requires the upstream register database or AMD hardware specification.
- The companion bit masks and field definitions in `mmhub_1_7_sh_mask.h` are outside this chunk; only offsets are visible here.
- Driver behavior that uses these macros, particularly SR-IOV VF/PF handling, XGMI GPUIOV enablement, PCIe ATS controls, and MARC programming, is outside this header slice. Local search shows common aperture and TLB macros consumed in `amdgpu/mmhub_v1_7.c`, but most HV/PF virtualization-specific macros are not directly exercised in the inspected consumer file.

