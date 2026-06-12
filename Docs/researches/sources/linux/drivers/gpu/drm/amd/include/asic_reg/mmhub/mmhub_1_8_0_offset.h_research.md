# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_27e0b4581003_0001: lines 1-2466
- chunk_328587ed8ebe_0002: lines 2467-3366

## Synthesized Findings

### chunk_27e0b4581003_0001 lines 1-2466

# Chunk Research: chunk_27e0b4581003_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`
Line range: 1-2466

## Scope

This chunk is the opening slice of the generated MMHUB 1.8.0 register-offset header. It contains the AMD MIT-style license, opens the `_mmhub_1_8_0_OFFSET_HEADER` include guard, and defines MMHUB register offset macros plus their `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It has no C functions, structs, enums, inline helpers, or executable statements. Visible address blocks cover the five DAGB decoders, the five MMEA decoders, and the beginning of the PCTL decoder:

- `aid_mmhub_dagb_dagbdec0` at base address `0x60000`, lines 28-287, `regDAGB0_*`.
- `aid_mmhub_dagb_dagbdec1` at base address `0x60200`, lines 288-543, `regDAGB1_*`.
- `aid_mmhub_dagb_dagbdec2` at base address `0x60400`, lines 544-795, `regDAGB2_*`.
- `aid_mmhub_dagb_dagbdec3` at base address `0x60600`, lines 796-1047, `regDAGB3_*`.
- `aid_mmhub_dagb_dagbdec4` at base address `0x60800`, lines 1048-1299, `regDAGB4_*`.
- `aid_mmhub_ea_mmeadec0` at base address `0x60c00`, lines 1300-1525, `regMMEA0_*`.
- `aid_mmhub_ea_mmeadec1` at base address `0x61100`, lines 1526-1751, `regMMEA1_*`.
- `aid_mmhub_ea_mmeadec2` at base address `0x61600`, lines 1752-1977, `regMMEA2_*`.
- `aid_mmhub_ea_mmeadec3` at base address `0x61b00`, lines 1978-2202, `regMMEA3_*`.
- `aid_mmhub_ea_mmeadec4` at base address `0x62000`, lines 2203-2427, `regMMEA4_*`.
- `aid_mmhub_pctldec0` at base address `0x62a00`, lines 2428-2466, partial `regPCTL0_*`.

## APIs And Data Defined

The public API surface is a set of C preprocessor macros named `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`. The `reg<REGISTER>` macro provides a register offset, while the paired `*_BASE_IDX` macro selects the MMHUB segment index used by SOC15 register-address helpers. All visible `*_BASE_IDX` values in this chunk are `0`.

The chunk contains 2,400 visible `#define` lines: 1,201 offset-like macros and 1,199 `*_BASE_IDX` macros. The mismatch is expected for this slice because the include guard macro is counted as an offset-like define and the range ends immediately after `regPCTL0_SLICE4_CFG_DAGB_BUSY`, before its paired `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX` on line 2467.

Major visible register families include:

- DAGB read-client and write-client configuration: `RDCLI0` through `RDCLI15`, `WRCLI0` through `WRCLI15`, read/write control, GMI control, address/data DAGB routing, max-burst and lazy-timer controls, virtual-channel controls, credit controls, and pending-status registers.
- DAGB cache, snoop, and allocation controls: `RDCLI_GPU_SNOOP_OVERRIDE`, `WRCLI_GPU_SNOOP_OVERRIDE`, override-value registers, no-allocate override registers, SDP priority and reserve registers, fatal-error controls/status, FIFO/credit status, perf counters, and `L1TLB_REG_RW`.
- Repeated DAGB instances 0-4. `DAGB0` has 256 visible defines, `DAGB1` has 252, and `DAGB2` through `DAGB4` each have 248 in this slice. The numeric offsets are instance-strided from `0x0000` through `0x090f` region coverage.
- MMEA arbitration and client grouping: DRAM/GMI/IO read and write client-to-group maps, combine flush controls, group burst controls, priority aging, queuing, fixed priority, urgency, urgency masking, and quantized priority controls.
- MMEA SDP and reliability controls: SDP arbitration and priority registers, credits, tag/VCC/VCD reserves, request control, misc registers, latency sampling, perf counter result/config registers, correctable and uncorrectable error status registers, DSM controls, clock control, EDC mode, and always-on misc state.
- Partial PCTL deep-sleep and slice state: `regPCTL0_CTRL`, MMHUB deep-sleep inband/override registers, power-gating deep-sleep ignore registers, and per-slice DAGB busy/deep-sleep allow controls for slices 0-4 up to `regPCTL0_SLICE4_CFG_DAGB_BUSY`.

## Control Flow

There is no runtime control flow inside this chunk. Its effect is through compile-time symbol substitution in MMIO access macros and RAS register tables.

Typical consuming flow:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this header with `mmhub_1_8_0_sh_mask.h`.
2. Register access macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET` paste or reference `reg##_BASE_IDX` and `reg` together.
3. `SOC15_REG_OFFSET(ip, inst, reg)` expands through `adev->reg_offset[ip##_HWIP][inst][reg##_BASE_IDX] + reg`, so the offset and base-index macros in this header jointly select an absolute MMIO address.
4. Runtime MMHUB initialization, GART setup, TLB/cache programming, snoop override programming, fault handling, RAS query/reset, and clock-gating hooks then read or write those computed addresses.

Visible examples from the consumer include `mmhub_v1_8_init_snoop_override_regs()`, which computes a DAGB instance stride as `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and loops over five DAGB instances with `RREG32_SOC15_OFFSET`/`WREG32_SOC15_OFFSET`. RAS tables use `AMDGPU_RAS_REG_ENTRY(MMHUB, 0, regMMEA*_CE_ERR_STATUS_LO, regMMEA*_CE_ERR_STATUS_HI)` and corresponding UE status registers; that macro captures both offset and `*_BASE_IDX` values for later address construction.

## State And Data Effects

This header has no mutable state and performs no reads or writes directly. Its constants define compile-time address data for hardware state that is mutated elsewhere.

Consumer-visible state affected by these constants includes DAGB read/write client routing, virtual-channel and credit policy, GPU snoop override bits, SDP arbitration and reserve policy, fatal-error status/control, performance counters, MMEA DRAM/GMI/IO priority and grouping policy, MMEA RAS status, DSM/EDC control, and PCTL deep-sleep gating inputs.

The offset/base-index pair is the key data invariant. A correct offset with an incorrect `*_BASE_IDX`, or the reverse, computes the wrong absolute register address. Since all visible base indexes are `0`, the chunk relies on the MMHUB HWIP segment table at index 0 being the correct segment for these generated offsets.

## Dependencies

- Direct consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`.
- Matching field-definition header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`.
- Register-address helpers: `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and their `_OFFSET` variants.
- RAS address table helpers: `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.h`, especially `AMDGPU_RAS_REG_ENTRY` and `AMDGPU_RAS_REG_ENTRY_OFFSET`.
- Runtime base-address data: `adev->reg_offset[MMHUB_HWIP][inst][segment]`, populated outside this header by ASIC discovery/SOC15 initialization code.
- Device control state in consumers: `adev->aid_mask`, `adev->gmc`, `adev->vmhub`, SR-IOV checks, PSP register programming helpers, and RAS query/reset helpers.

## Risks And Invariants

- This is generated hardware ABI data. Editing numeric offsets, instance numbers, or base-index values can silently redirect MMIO reads/writes to unrelated registers.
- Token names are part of the API. Consumers pass names such as `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` or `regMMEA0_CE_ERR_STATUS_LO` to macros that require the exact matching `*_BASE_IDX` symbol.
- DAGB instance stride is used programmatically by `mmhub_v1_8_init_snoop_override_regs()`. The distance between `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE` must continue to represent the per-DAGB stride for all five instances.
- Repeated MMEA blocks must stay aligned by instance. RAS tables assume `MMEA0` through `MMEA4` each expose matching CE/UE status low/high registers.
- Gaps in offset values are not necessarily errors; they may represent reserved or undocumented hardware addresses. A validator must not require contiguous offsets across every visible block.
- Duplicate structural patterns are intentional. A de-duplication refactor would be inappropriate because the macro names themselves encode hardware instance identity.
- The include guard opens in this chunk and closes after the requested range, so this slice is not a standalone compilable header.
- Line 2466 ends on an offset macro without its paired base-index macro. Pair-completeness checks must account for the chunk boundary.

## Unresolved Cross-Chunk References

- `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX` appears immediately after this chunk on line 2467 and pairs with the final visible offset macro at line 2466.
- The remainder of the PCTL0 block after line 2466 defines additional slice deep-sleep controls and misc registers that are not visible here.
- Later chunks of this same header define MMVM/VM context, invalidation, ATC/L2TLB performance, CANE, and the closing `#endif`; those are needed for a complete per-file register-map summary.
- Field-level meanings for all registers are outside this offset header and require `mmhub_1_8_0_sh_mask.h` plus hardware documentation or generated register database context.
- Absolute MMIO addresses cannot be resolved from this chunk alone because `adev->reg_offset` population and the MMHUB segment table are external.
- The generator/source database for these offsets is not present in the chunk, so the authoritative reason for reserved gaps, block sizes, and per-block ordering remains external.


### chunk_328587ed8ebe_0002 lines 2467-3366

# Chunk Research: chunk_328587ed8ebe_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`
Line range: 2467-3366

## Scope

This chunk covers the final 900 lines of `mmhub_1_8_0_offset.h`, starting inside the `aid_mmhub_pctldec0` register-offset block and ending at the header guard `#endif`. The file is a generated-style AMDGPU ASIC register offset header: it exports preprocessor constants for MMHUB 1.8.0 register offsets plus matching `_BASE_IDX` constants. There are no C functions, structs, enums, inline helpers, or executable statements in this chunk.

## APIs and Exports

The public interface in this chunk is a large set of `#define` macros consumed by driver code that performs register reads/writes through AMDGPU register access helpers. Every register macro maps a symbolic name to an offset value, and every corresponding `*_BASE_IDX` macro is `0` in this chunk.

Visible register blocks and exported macro families:

- Lines 2467-2483 complete the tail of `aid_mmhub_pctldec0`, including `regPCTL0_SLICE4_CFG_DS_ALLOW`, `regPCTL0_SLICE4_CFG_DS_ALLOW_IB`, `regPCTL0_UTCL2_MISC`, and `regPCTL0_SLICE0_MISC` through `regPCTL0_SLICE4_MISC`.
- Lines 2486-2503 define `aid_mmhub_l1tlb_vml1dec` L1 TLB status registers `regMC_VM_MX_L1_TLB0_STATUS` through `regMC_VM_MX_L1_TLB7_STATUS`.
- Lines 2506-2525 define L1 perf counter control and result registers under `aid_mmhub_l1tlb_vml1pldec` and `aid_mmhub_l1tlb_vml1prdec`.
- Lines 2528-2569 define ATC L2 control, cache data, status, clock/power, DSM index/control, and RT class registers under `aid_mmhub_utcl2_atcl2dec`.
- Lines 2572-2655 define VM L2 control/status, dummy and protection fault registers, context identity aperture registers, bank-select, parity, clock/busy, ECC/EDC index/control/status registers under `aid_mmhub_utcl2_vml2pfdec`.
- Lines 2658-3065 define VM context and invalidation registers under `aid_mmhub_utcl2_vml2vcdec`: context control for contexts 0-15, context disable, invalidation engine semaphores/requests/acks for engines 0-17, invalidation address ranges for engines 0-17, and page table base/start/end address pairs for contexts 0-15.
- Lines 3068-3116 define shared VM platform registers under `aid_mmhub_utcl2_vmsharedpfdec`, including NB MMIO/PCI, DRAM top, FB offset, system aperture defaults, steering, virtual reset request, memory power, cacheable DRAM ranges, APT, local HBM, UTCL2 clock, XGMI LFB, cacheable DRAM control, and host mapping.
- Lines 3120-3136 define shared VM virtual-context registers under `aid_mmhub_utcl2_vmsharedvcdec`, including FB location, AGP range/base, system aperture low/high, and MX L1 TLB control.
- Lines 3140-3265 define hypervisor/shared virtualization registers under `aid_mmhub_utcl2_vmsharedhvdec`, including per-VF FB size offsets for VF0-VF15, IOMMU MMIO/control/performance registers, MARC base/reloc/length ranges, PCIe ATS control for PF and VF0-VF15, active function ID, and XGMI GPU IOV enable.
- Lines 3268-3283 define ATC L2 perf counter result and configuration registers.
- Lines 3286-3313 define MC VM L2 perf counter configuration and result registers.
- Lines 3316-3349 define L2 TLB status, GPUVA/VMID translation assist request/response registers, and L2 TLB perf counter configuration/result registers.
- Lines 3351-3364 define MM CANE clock/error status registers.

## Control Flow

There is no runtime control flow. The only ordering is textual and address-map driven:

1. Address-block comments identify the hardware decode block and base address.
2. Register macros define monotonically increasing offset constants within each block, with gaps where the hardware map reserves or omits addresses.
3. Each register macro is followed by its `_BASE_IDX` macro.
4. The chunk ends the include guard with `#endif`.

Driver control flow that uses these definitions is outside this chunk. Typical consumers will include this file, pass a `reg...` macro to register access wrappers, and combine the offset with a base-instance table selected by `_BASE_IDX`.

## State and Data Model

The chunk models hardware state locations, not software state. Important state groups represented by the offsets include:

- PCTL0 deep-sleep/slice state for UTCL2 and slice miscellaneous registers.
- L1 TLB status and L1 perf-counter state.
- ATC L2 cache/control/status, clock gating, memory power, and perf-counter state.
- VM L2 fault, aperture, ECC/EDC, cache parity, clock, and bank-selection state.
- Per-VM-context state for 16 contexts: context enable/control plus page table base, start, and end address pairs.
- Invalidation-engine state for 18 engines: semaphore, request, acknowledgment, and address-range registers.
- Shared aperture, frame buffer, AGP, DRAM, local HBM, XGMI, ATS, IOMMU, and virtualization state.
- L2 TLB translation-assist and performance-monitoring state.
- MM CANE clock gating and correctable/uncorrectable error status.

All offset values are integer preprocessor constants. The `_BASE_IDX` values are uniformly `0`, implying this register header expects a single base-index selection for these named MMHUB registers.

## Dependencies

This chunk depends on the surrounding header guard that begins before the chunk and closes at line 3366. It has no local includes and introduces no type dependencies.

External dependencies are implicit:

- AMDGPU MMHUB driver code must include this offset header together with matching mask/shift headers, register access macros, and base address tables for MMHUB 1.8.0.
- The symbolic names must stay synchronized with the hardware register specification and any generated `*_sh_mask.h` companion file.
- Consumers must use the correct ASIC family/version. These offsets are not interchangeable with other MMHUB versions unless the hardware register map is identical.

## Risks and Edge Cases

- This is pure register-map data, so a wrong offset silently redirects driver MMIO access to the wrong hardware register. That can cause invalid memory-management configuration, bad fault handling, failed TLB invalidation, or virtualization isolation problems.
- The chunk starts inside an address block. The first visible line is `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX`, whose paired register macro appears before this chunk. Merged research must preserve that the `aid_mmhub_pctldec0` block began in the previous chunk.
- Repeated families are easy to corrupt during manual edits. Invalidation engines cover 0-17, VM contexts cover 0-15, VF-specific ATS and FB-size registers cover 0-15, and MARC ranges cover 0-3. Off-by-one omissions would be hard to catch by compilation alone if no consumer references the missing symbol.
- Address gaps are visible and should not be compacted. Examples include gaps between `regATC_L2_CNTL2` and `regATC_L2_CACHE_DATA0`, between `regVM_L2_PROTECTION_FAULT_DEFAULT_ADDR_HI32` and `regVM_L2_CONTEXT1_IDENTITY_APERTURE_LOW_ADDR_LO32`, and between several shared VM registers. These gaps likely correspond to reserved hardware addresses.
- All `_BASE_IDX` macros are `0`; if future hardware variants expose multiple instances, generated data and consumers may need review rather than assuming base index zero remains valid.
- The register names encode hardware concepts such as ATS, IOMMU, XGMI, GPU IOV, MARC, ECC, EDC, and CANE. Their semantics are not defined in this offset-only file, so behavior must be inferred from companion mask headers and driver usage.

## Unresolved Cross-Chunk References

- The file header, license, include guard opening, and early address blocks are outside this chunk.
- The beginning of `aid_mmhub_pctldec0` is in the previous chunk; this chunk only contains its trailing slice-4/base-index and miscellaneous register definitions.
- Companion field mask/shift definitions for these registers are not present in this file and must be researched in matching MMHUB 1.8.0 mask headers or generated register documentation.
- Actual read/write paths, TLB invalidation procedures, VM context programming, fault handling, perf-counter setup, and virtualization use are outside this header and must be resolved from AMDGPU source files that include these macros.

