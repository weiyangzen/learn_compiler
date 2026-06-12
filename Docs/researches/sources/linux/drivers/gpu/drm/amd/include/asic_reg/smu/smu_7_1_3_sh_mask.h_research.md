# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fa1a61c8ba64_0001: lines 1-4613
- chunk_b61ed238f568_0002: lines 4614-6087

## Synthesized Findings

### chunk_fa1a61c8ba64_0001 lines 1-4613

# Chunk Research: chunk_fa1a61c8ba64_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`
Line range: 1-4613

## Scope

This chunk is the first 4,613 lines of the generated-style SMU 7.1.3 register field mask header. It contains the file license block, include guard start, and C preprocessor constants only. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range.

The visible API is a large set of `#define` constants following the AMD register-header convention: `REGISTER__FIELD_MASK` defines the bit mask for a hardware field, and `REGISTER__FIELD__SHIFT` defines its low-bit shift. Consumers combine these constants with register-address definitions from `smu_7_1_3_d.h` and register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask operations.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for several SMU, clock, power, thermal, and table register families:

- Header identity and guard: `SMU_7_1_3_SH_MASK_H` starts at line 25 and remains open past this chunk.
- Clock and PLL control fields: `GCK_SMC_IND_*`, `GCK_MCLK_FUSES`, `CG_DCLK/VCLK/ECLK/ACLK/MCLK_*`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_BYPASSCLK_SEL`, clock pin controls, thermal clock selection, miscellaneous clock controls, PLL test controls, and `GCK_ADFS_CLK_BYPASS_CNTL1`.
- SMC/SMU indirect access and mailbox fields: `SMC_IND_INDEX/DATA`, indexed `SMC_IND_INDEX_0..7` and `SMC_IND_DATA_0..7`, `SMC_IND_ACCESS_CNTL` auto-increment bits, `SMC_MESSAGE_0..11`, `SMC_RESP_0..11`, `SMC_MSG_ARG_0..11`, SMU indirect mirrors `SMU_IND_INDEX_0..7`, `SMU_IND_DATA_0..7`, and `SMU_SMC_IND_INDEX/DATA`.
- SMC syscon and scratch fields: reset, clock, wake-on-IRQ, miscellaneous, message argument, program counter, and scratch definitions such as `SMC_SYSCON_RESET_CNTL`, `SMC_SYSCON_CLOCK_CNTL_*`, `SMC_SYSCON_MISC_CNTL`, `SMC_SYSCON_MSG_ARG_0`, `SMC_PC_C`, and `SMC_SCRATCH9`.
- GPIO pad fields: pad software interrupt status, pad strength, mask/A/enable/output registers, pin straps 0-30, interrupt status/ack/enable/type/polarity, external trigger controls, receiver select, pull-up, and pull-down fields.
- Reset/fuse/status fields: `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, `RCU_VIRT_RESET_REQ`, `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, GIO/IOC fuses, test efuse fields, ID straps, fuse-control fields, harvest fuses, SMU firmware/status/input/efuse fields, firmware flags, TDC status/averages/limits, and `FEATURE_STATUS`.
- Memory-controller arbitration table fields: `MCARB_DRAM_TIMING_TABLE_1..96` serialize repeated entries for DRAM timing, timing2, padding, and burst-time values.
- Dynamic power management table fields: `DPM_TABLE_1..440` cover graphics, memory, link, UVD, VCE, ACP, SAMU, ULV, SMIO, boot levels, thermal/voltage intervals, BAPM coefficients, temperature/voltage limits, clock-stretcher data, and related policy-table fields.
- Soft register and PM fuse table fields: `SOFT_REGISTERS_TABLE_1..30` and `PM_FUSES_1..15` describe firmware-visible timers, activity averages, enabled-level masks, log buffer addresses, load status, load-line data, TDC/LPML/fan/leakage values, and reserved slots.
- SMU PM status table fields: `SMU_PM_STATUS_0..127` expose full-width `DATA` masks for each 32-bit status slot.
- Thermal and fan/tachometer fields: `CG_THERMAL_INT_*`, `CG_THERMAL_CTRL`, `CG_THERMAL_STATUS`, `CG_MULT_THERMAL_*`, `THM_TMON2_*`, `CG_FDO_CTRL0..2`, `CG_TACH_*`, `CC_THM_STRAPS0`, and many `THM_TMON{0,1,2}_{RDIL,RDIR,INT,DEBUG,STATUS}` fields.
- The chunk ends after the first three macros for `GENERAL_PWRMGT`: `GLOBAL_PWRMGT_EN_MASK`, `GLOBAL_PWRMGT_EN__SHIFT`, and `STATIC_PM_EN_MASK`.

Many definitions describe full 32-bit payload fields with mask `0xffffffff` and shift `0x0`; these are register/table words rather than narrow bitfields. Other definitions pack byte, halfword, or individual enable/status bits into shared 32-bit registers.

## Control Flow

There is no direct control flow in this chunk. The constants affect execution indirectly through driver code that composes or decodes SMU register values:

1. A VI-era AMDGPU or powerplay source includes `smu_7_1_3_d.h` for register addresses and this header for masks and shifts.
2. Driver code reads or writes MMIO/SMC registers using the address macro and a field mask/shift macro pair.
3. Firmware mailbox, DPM table, fuse, thermal, fan, and status handling then depends on the packed bit layout encoded here.

The most important flow implied by the visible definitions is register access sequencing rather than C branching: SMC indirect index/data registers select target addresses, mailbox message/response/argument fields move commands between the host driver and SMU firmware, and DPM/thermal/fuse tables encode state consumed or produced by firmware.

## State And Data Effects

This chunk has no local mutable state and performs no reads or writes. It defines constants for mutable hardware and firmware-visible state:

- Clock/PLL state controls dividers, bypass paths, reset/power/update bits, spread-spectrum parameters, and clock pin muxing.
- SMC/SMU mailbox and indirect-access state controls how the host driver addresses SMU registers and exchanges messages, arguments, and responses.
- Fuse and strap state exposes hardware configuration, feature disablement, revision IDs, harvest data, debug restrictions, and boot-time voltage/frequency IDs.
- DPM table state encodes policy for graphics, memory, PCIe link, UVD, VCE, ACP, SAMU, voltage rails, thermal throttling, BAPM, ULV, SMIO patterns, and boot levels.
- Soft register and PM status slots are firmware communication surfaces for activity averages, enabled DPM levels, DRAM logging addresses, load status, counters, and opaque 32-bit status words.
- Thermal/fan/tachometer state includes interrupt thresholds and status bits, CTF/DPM thermal controls, TMON sensor data, fan duty/ramp parameters, tach period data, and thermal strap controls.

The failure mode for this file is not local memory corruption. A wrong mask, shift, or macro name can cause a consumer to preserve, clear, set, or decode the wrong hardware field, which may break power management, thermal protection, firmware handshakes, clock programming, or fuse interpretation.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_d.h`; this chunk does not define `mm...` register addresses.
- Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c`, `polaris_baco.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.c`, `polaris10_smumgr.c`, `vegam_smumgr.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`.
- Some consumers include only `smu_7_1_3_d.h` and use register addresses without this mask header, for example `gfx_v8_0.c` and `mxgpu_vi.c`.
- Common AMDGPU register helper macros and MMIO accessors are external dependencies. They rely on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` spellings when token pasting field names.
- Adjacent SMU generation headers, such as `smu_7_1_0_sh_mask.h`, contain similar macro families, but the 7.1.3 values and table numbering must be treated as ASIC-specific contract data.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed bit value can silently program or read the wrong hardware field.
- Macro spelling is part of the API. Renaming a macro can break token-pasting consumers even if the numeric value is preserved.
- Repeated indexed families must remain aligned. Examples include SMC/SMU indirect register instances, mailbox slots, GPIO pinstrap and interrupt ack bits, MCARB table words, `DPM_TABLE_*` entries, PM status slots 0-127, and thermal sensor RDIL/RDIR arrays.
- Full-width masks are intentional. Consumers must not assume all fields can be shifted into a small integer lane.
- Several fields are safety critical for power and thermal behavior, especially thermal interrupt masks/status, `FEATURE_STATUS`, voltage/frequency DPM fields, fuse disable bits, and `GENERAL_PWRMGT` fields that continue after this chunk.
- This file is generated hardware-description data. Manual edits risk divergence from the hardware register database and from `smu_7_1_3_d.h`.

## Unresolved Cross-Chunk References

- The header guard opened in this chunk is not closed here; the closing `#endif` is after the requested range.
- `GENERAL_PWRMGT` starts at lines 4611-4613 but continues in the next chunk with `STATIC_PM_EN__SHIFT`, thermal-protection controls, ACPI low-voltage and VID controls, counter controls, spread-spectrum enablement, spare fields, and the register's final mask/shift entries.
- Later power-management, voltage, clock, thermal, and fan-control register groups are outside this chunk. Whole-file analysis must merge them with the early clock/SMU/DPM/thermal families summarized here.
- Absolute MMIO addresses and base-index data are outside this file in `smu_7_1_3_d.h`; this chunk alone cannot determine register offsets.
- Runtime programming paths are outside this header. The visible consumers include SMU managers, BACO handlers, common SMU7 powerplay code, and UVD code, but this chunk does not show which subset of the thousands of macros each path uses.


### chunk_b61ed238f568_0002 lines 4614-6087

# Chunk Research: chunk_b61ed238f568_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`
Line range: 4614-6087

## Scope

This chunk is the tail of an AMD SMU 7.1.3 register field mask header. It contains only C preprocessor constants: paired `*_MASK` and `*__SHIFT` macros for 32-bit hardware register fields, followed by the closing include guard at line 6087. There are no functions, structs, enums, inline helpers, runtime branches, or data allocations in this chunk.

The range starts in the middle of the `GENERAL_PWRMGT` register definition. The `GENERAL_PWRMGT__STATIC_PM_EN_MASK` macro and earlier `GENERAL_PWRMGT` fields are immediately before the requested range, while this chunk begins with `GENERAL_PWRMGT__STATIC_PM_EN__SHIFT`.

## API Surface

The exported API is a large set of globally visible preprocessor names. Driver code includes this header, usually together with a matching address-definition header, then uses these constants with register read/modify/write helpers such as `RREG32*`, `WREG32*`, and field packing/extraction macros.

Major macro families visible in this chunk:

- `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, and `SCLK_PWRMGT_CNTL`: power-management enable/disable, thermal protection, voltage power management, ACPI low-voltage behavior, GPU counter controls, northbridge slow mode, and SCLK dynamic/light-sleep control fields.
- `TARGET_AND_CURRENT_PROFILE_INDEX` and `_1`: current and target performance-state indexes for state, MCLK, SCLK, LCLK, VDDCI, MVDD, VDDC, and PCIe domains.
- `PWR_PCC_CONTROL` and `PWR_PCC_GPIO_SELECT`: PCC polarity and GPIO-selection fields.
- `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`: repeated frequency-transition throttling vote-enable maps for BIF, HDP, ROM, IH semaphore, PDMA, DRM, IDCT, ACP, SDMA, UVD, VCE, DC/AZ, SAM, AVP, GRBM instances 0-15, and RLC. Each register uses bit positions 0 through 30; bit 31 is not described in this chunk.
- `PLL_TEST_CNTL`, `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, `CG_DISPLAY_GAP_CNTL2`, and `CG_ACPI_CNTL`: PLL test selection/counting, static-screen thresholding, display-gap/VBI timing, VBI prediction, and SCLK ACPI division/skip controls.
- `SCLK_DEEP_SLEEP_CNTL`, `SCLK_DEEP_SLEEP_CNTL2`, `SCLK_DEEP_SLEEP_CNTL3`, `SCLK_DEEP_SLEEP_MISC_CNTL`, `LCLK_DEEP_SLEEP_CNTL`, and `LCLK_DEEP_SLEEP_CNTL2`: deep-sleep dividers, hysteresis, enable bits, and masks for busy/idle/wake signals across SCLK, LCLK, memory controller, BIF, UVD, VCE, RLC, HDP, ROM, PDMA, SDMA, SAM, GRBM, and related blocks.
- `CG_ULV_PARAMETER` and `SCLK_MIN_DIV`: ultra-low-voltage thresholds and SCLK minimum divider fields.
- `PWR_AVFS_SEL`, `PWR_AVFS_CNTL`, and `PWR_AVFS0_CNTL_STATUS` through `PWR_AVFS27_CNTL_STATUS`: AVFS selection/control/status fields, including local MM bus control, PSM scan/gate/reset/enable controls, isolation/reset controls, per-channel output data, TDO, and alarm flags.
- `PWR_CKS_ENABLE` and `PWR_CKS_CNTL`: clock-stretch enable, reset/static enable, droop handling, handshake enables, sample/wait sizing, stretch amount, LDO reference/ready count, and low-frequency behavior controls.
- `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER_DEBUG`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER2_DEBUG`, and `PWR_DISP_TIMER_CONTROL2`: two display-timer interrupt blocks with count, enable/disable/mask/status acknowledge/type/mode, debug state, run value, and pulse width fields.
- `VDDGFX_IDLE_PARAMETER`, `VDDGFX_IDLE_CONTROL`, and `VDDGFX_IDLE_EXIT`: VDDGFX idle thresholds, enable/detect/force-exit/state bits, and BIF exit request.
- `LCAC_MC0` through `LCAC_MC7` and `LCAC_CPL`: LCAC measurement controls, thresholds, block/signal IDs, and full-width override select/value registers.
- `ROM_SMC_IND_INDEX`, `ROM_SMC_IND_DATA`, `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`: ROM indirect addressing/data, ROM clocking/timing, page mirror setup, busy/done status, software command sizing/addressing, and 64 full-width software data registers.
- `GC_CAC_CGTT_CLK_CTRL`, `SE_CAC_CGTT_CLK_CTRL`, `GC_CAC_LKG_AGGR_LOWER`, `GC_CAC_LKG_AGGR_UPPER`, `GC_CAC_WEIGHT_CU_0` through `_7`, `GC_CAC_ACC_CU0` through `_CU15`, and `GC_CAC_OVRD_CU`: graphics/SE CAC clock-gating timing, leakage aggregate halves, CU signal weights, per-CU accumulators, and CU override select/value fields.
- `CURRENT_PG_STATUS` and `PWR_SVI2_STATUS`: VCE/UVD power-gating status masks and SVI2 plane VID fields.

## Control Flow

There is no executable control flow. The only sequencing is textual:

- Each register field is exposed as a mask constant and usually a corresponding shift constant.
- Repeated register families are laid out contiguously, which suggests generation from an ASIC register database rather than hand-written logic.
- The file-level include guard is closed at line 6087, so this chunk also terminates the header.

Downstream control flow emerges only where driver code reads or writes the addressed registers using these constants. For example, usage scans show `GENERAL_PWRMGT__*` masks being consumed by legacy DPM paths and `smu_7_1_3_sh_mask.h` being included by SMU7 common/powerplay/SMU manager modules.

## State Modeled

The chunk models hardware state, not software-owned state. The macros describe bit layout for:

- Global and static power-management enablement.
- Thermal protection, ACPI low-power states, voltage management, spread spectrum, and GPU counter behavior.
- Clock, deep-sleep, idle, display-timer, clock-stretch, and AVFS control/status registers.
- Frequency transition vote enables across multiple IP blocks and GRBM instances.
- ROM access command/data/status registers.
- LCAC and GC CAC power/activity measurement and override registers.
- UVD/VCE power-gating and SVI2 voltage-ID status.

The macros do not store values themselves; they are constants used to interpret or build 32-bit register values.

## Dependencies

Direct in-chunk dependencies are minimal because the file is pure macro definitions. Practical dependencies include:

- Matching SMU 7.1.3 register address definitions, likely in the same generated `asic_reg/smu` family, which provide `mm*` or `ix*` register names for these field masks.
- AMDGPU register access helpers and field manipulation conventions used elsewhere in the driver tree.
- Include ordering that prevents incompatible ASIC-generation mask headers from defining the same unqualified macro names in one translation unit.
- The file-level include guard `SMU_7_1_3_SH_MASK_H`, opened before this chunk and closed at line 6087.

## Risks

- A wrong mask or shift silently targets the wrong hardware bits. The affected areas include power management, clock gating, AVFS, ROM access, and voltage/status reporting, so mistakes can cause instability rather than simple compile errors.
- Many macro names are generic to register names and are not prefixed with the ASIC generation. Including multiple ASIC mask headers in one C file can create macro redefinition conflicts if include guards do not isolate the exact header set.
- The chunk starts mid-register: consumers need the previous chunk for the complete `GENERAL_PWRMGT` field set, including the mask paired with line 4614 and earlier global power-management fields.
- Some field names naturally end in `_MASK`, producing generated macro names such as `SCLK_DEEP_SLEEP_CNTL__SCLK_RUNNING_MASK_MASK`. These are valid but easy to misread in manual changes or scripted parsing.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` are mask-only definitions here with no shift macros, unlike most other fields. That may be intentional for one-bit status flags, but consumers expecting every mask to have a shift need to special-case them.
- Several constants cover the top bit or all 32 bits, such as `0x80000000` and `0xffffffff`. They are common in generated register headers, but call sites must use unsigned-safe operations when combining, complementing, or shifting them.
- Naming style is not uniform: most fields are uppercase, while AVFS fields include mixed-case names such as `AvfsSel`, `MmBusIn`, and `PsmEn`. Case-sensitive tooling should not assume one naming convention.

## Unresolved Cross-Chunk References

- The beginning of `GENERAL_PWRMGT` is in the previous chunk. This chunk includes `GENERAL_PWRMGT__STATIC_PM_EN__SHIFT` but not the paired mask definition immediately before it.
- The include guard opening, generated-file provenance, and any header comments are in earlier chunks.
- Register address macros for these field definitions are outside this chunk and possibly outside this header.
- Semantic meaning for hardware block abbreviations such as `SAM`, `AVP`, `LCAC`, `CAC`, `CPL`, `PCC`, and `CKS` is not defined in this range; interpretation depends on surrounding AMD register documentation and driver usage.
- There is no following source content after line 6087 because this chunk closes the header.

