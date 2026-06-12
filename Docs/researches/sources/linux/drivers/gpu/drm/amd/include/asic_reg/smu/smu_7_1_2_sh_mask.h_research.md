# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_05a1decbb754_0001: lines 1-4518
- chunk_26acfdf29214_0002: lines 4519-5838

## Synthesized Findings

### chunk_05a1decbb754_0001 lines 1-4518

# Chunk Research: chunk_05a1decbb754_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`
Line range: 1-4518

## Scope

This chunk is the first 4,518 lines of a generated-style AMD SMU 7.1.2 register field mask header. It contains the file license, the opening include guard, and C preprocessor `#define` constants only. No functions, structs, enums, inline helpers, executable statements, or closing `#endif` are present in this range.

The exported macro pattern is the standard AMD register-field API:

- `REGISTER__FIELD_MASK` gives the bit mask for a register field.
- `REGISTER__FIELD__SHIFT` gives the low bit position for that field.

These constants are paired with register-address constants from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h`, such as `mmGCK_SMC_IND_DATA`, `ixCG_SPLL_FUNC_CNTL`, `mmSMC_MESSAGE_0`, and thermal/fan/DPM table addresses.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for several SMU hardware areas.

Clock, PLL, and bypass control fields appear near the start of the file. These include GCK/SMC indirect index/data fields, DCLK/VCLK/ECLK/ACLK divider and direct-control fields, DFS bypass selectors for ECLK/LCLK/EVCLK/DCLK/VCLK/DISPCLK/DPREFCLK/ACLK/ADIVCLK/PSPCLK/SAMCLK/SCLK, SPLL function/status/control fields, spread-spectrum fields, MPLL bypass clock selection, clock-pin controls, thermal clock controls, miscellaneous clock controls, PLL test controls, and ADFS clock bypass controls.

SMC and SMU indirect access and mailbox fields are defined next. The chunk covers `SMC_IND_INDEX/DATA`, indexed `SMC_IND_INDEX_0` through `SMC_IND_INDEX_7`, `SMC_IND_ACCESS_CNTL` auto-increment bits for index windows 0-15, `SMC_MESSAGE_0` through `SMC_MESSAGE_11`, matching `SMC_RESP_*`, and `SMC_MSG_ARG_0` through `SMC_MSG_ARG_11`. It also defines SMU syscon reset/clock/misc fields, `SMC_SYSCON_MSG_ARG_0`, program counter `SMC_PC_C`, and scratch value `SMC_SCRATCH9`.

GPIO pad fields cover software interrupt status, pad strength, mask/output-enable/value registers, pin straps 0-30, interrupt status/ack/enable/type/polarity fields, external trigger selection/clear/read fields, receiver select, pull-up enable, and pull-down enable.

RCU, fuse, firmware, and feature-status fields describe boot/reset and platform configuration state. Visible groups include `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, virtual reset request fields, RCU/SMU/GIO/test/harvest fuse fields, `SMU_MAIN_PLL_OP_FREQ`, `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`, `SMU_EFUSE_0`, `FIRMWARE_FLAGS`, TDC status/current/VRM limit fields, and `FEATURE_STATUS` bits for SCLK/MCLK/LCLK/UVD/VCE/ACP/SAMU/PCIe DPM, BAPM, LPMX, NBDPM, LHTC, voltage controller, TDC limiting, GPU CAC, AVS, SPMI, and forced DPM modes.

The largest portion of the chunk is the SMU DPM table map, `DPM_TABLE_1` through `DPM_TABLE_490`. These macros flatten a firmware-facing power-management table into 32-bit register/table-word fields. The visible subgroups include PID controller parameters, system flags, VR configuration, SMIO patterns, VDDC/VDDGFX/VDDCI/MVDD level counts and voltage tables, BAPM leakage/VID tables, graphics DPM levels 0-7, memory ACPI and memory DPM levels, link levels 0-7, ACPI level fields, UVD/VCE/ACP/SAMU levels, clock divisors, spread-spectrum payloads, activity thresholds, watermark and hysteresis fields, clock-stretcher tables, and related reserved/padding words.

Memory-controller and fan/soft-register tables are also mapped. The chunk defines `MCARB_DRAM_TIMING_TABLE_1` through `MCARB_DRAM_TIMING_TABLE_96`, `MC_REGISTERS_TABLE_1` through `MC_REGISTERS_TABLE_81`, `FAN_TABLE_1` through `FAN_TABLE_9`, `SOFT_REGISTERS_TABLE_1` through `SOFT_REGISTERS_TABLE_30`, and `PM_FUSES_1` through `PM_FUSES_15`.

Later fields expose status and thermal/fan hardware state: `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`, thermal interrupt enable/control/status registers, thermal control/status/interrupt threshold fields, multiple thermal sensor control/status, fan duty/tachometer controls, thermal strap fields, and TMON sensor readout data. The chunk ends after defining only the `Z` mask and shift for `THM_TMON1_RDIL5_DATA`.

## Control Flow

There is no runtime control flow in this chunk. It is pure preprocessor data consumed by other driver code.

The control-flow pattern enabled by these macros is indirect:

1. A driver includes `smu_7_1_2_d.h` for register addresses and this header for field masks/shifts.
2. Code selects a register directly, through an SMC indirect index/data pair, or through a table abstraction.
3. Register helper macros or command-table entries combine a field mask, field shift, and value.
4. The resulting value is written to MMIO/indirect hardware registers, or a readback value is decoded.

Examples visible in the tree include BACO command tables using `mmGCK_SMC_IND_INDEX`, `mmGCK_SMC_IND_DATA`, `ixCG_SPLL_FUNC_CNTL`, `CG_SPLL_FUNC_CNTL__SPLL_BYPASS_EN_MASK`, `CG_SPLL_STATUS__SPLL_CHG_STATUS_MASK`, and related clock/PLL fields. SMU manager code also uses the same macro naming convention through indirect field helpers such as `PHM_READ_VFPF_INDIRECT_FIELD` and direct SMC message register writes.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. Its constants describe mutable state in SMU, clock, PLL, fuse, GPIO, thermal, fan, memory-controller, and power-management firmware tables.

Important state surfaces represented in this range include:

- Clock programming state for DCLK, VCLK, ECLK, ACLK, SPLL, MPLL bypass, clock pins, thermal clocks, deep-sleep clocks, and DFS/ADFS bypasses.
- SMC/SMU mailbox and indirect access state, including message IDs, responses, arguments, auto-increment behavior, syscon reset/clock state, firmware-load controls, and scratch/program-counter visibility.
- Platform and fuse-derived state for disabled blocks, revision/strap data, harvest data, IOMMU/VCE/UVD/ACP/DC disable flags, reset behavior, debug disable flags, and test/repair controls.
- Firmware power-management state through DPM, BAPM, voltage, clock, memory, PCIe link, multimedia-engine, fan, soft-register, PM fuse, and status table entries.
- Runtime thermal/fan state through interrupt thresholds, thermal status, fan duty/PWM controls, tachometer period, thermal straps, and TMON sensor data.

Incorrect values in this header would not corrupt local memory, but would change how consuming code programs hardware or decodes hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h` supplies the matching `mm...` and `ix...` address macros for this mask header. This chunk cannot identify absolute register addresses without that companion header.
- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c`.
- Consumer code depends on common AMDGPU/PowerPlay register helpers and command-table conventions that expect exact macro names in the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` forms.
- Same-family SMU headers such as `smu_7_1_0_sh_mask.h`, `smu_7_1_1_sh_mask.h`, `smu_7_1_3_sh_mask.h`, `smu_7_0_0_sh_mask.h`, and `smu_7_0_1_sh_mask.h` provide similar contracts for nearby ASIC revisions, but this file is the SMU 7.1.2-specific map.
- The chunk includes no type definitions for the DPM, fan, soft-register, or fuse tables. The semantic table layout is inferred from generated macro names and must be reconciled with firmware/table definitions elsewhere in the driver if field meaning or units are needed.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can silently set, clear, wait on, or decode the wrong hardware bit.
- Macro spelling is API surface. Token-pasting helpers and generated command/table definitions can break if a register or field macro is renamed even when the numeric value is unchanged.
- Register/table instance suffixes must remain aligned. Families such as `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `DPM_TABLE_*`, `SMU_PM_STATUS_*`, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, and TMON readout registers are position-sensitive.
- Many table fields are full-width `0xffffffff` payloads while others pack multiple 8-bit or 16-bit fields into one word. Consumers must use the defined masks rather than assume uniform field widths.
- Some fields represent write-one/ack/clear or handshake-like hardware behavior, including interrupt status ack fields, SPLL change/status fields, thermal interrupt set/clear bits, and external trigger clear/read bits. Misusing these masks can affect device state, not just readback interpretation.
- The header is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, from sibling ASIC revisions, and from the matching address header.
- The requested range starts at the opening of the file but ends mid-register group. Chunk-local completeness checks must account for the missing fields immediately after line 4518.

## Unresolved Cross-Chunk References

- The closing `#endif` for `SMU_7_1_2_SH_MASK_H` is outside this chunk because the full file has 5,838 lines.
- `THM_TMON1_RDIL5_DATA` is split by the requested boundary. Lines 4517-4518 define `Z_MASK` and `Z__SHIFT`; lines 4519-4522 in the next chunk define the same register's `VALID` and `TEMP` fields.
- Thermal sensor data continues after this chunk with the rest of `THM_TMON1_RDIL*`, likely additional `THM_TMON1_RDIR*`, and later thermal monitor groups. This chunk cannot provide the full thermal sensor readout map.
- The companion address header `smu_7_1_2_d.h` and enum header `smu_7_1_2_enum.h` are outside this chunk. Address values, enumerated field values, and legal programming values cannot be fully derived from this mask-only slice.
- Runtime behavior for BACO, SMU messaging, DPM table updates, fan control, thermal interrupt handling, and UVD/VCE users is implemented in other source files. This chunk shows the field contract those paths use, not the policy or sequencing logic itself.


### chunk_26acfdf29214_0002 lines 4519-5838

# Chunk Research: chunk_26acfdf29214_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`
Line range: 4519-5838

## Scope

This chunk is the final portion of `smu_7_1_2_sh_mask.h`. It contains preprocessor `#define` constants for SMU 7.1.2 register bit masks and bit shifts, then closes the include guard with `#endif /* SMU_7_1_2_SH_MASK_H */` at line 5838. There are no functions, structs, inline helpers, control statements, or runtime data objects in this range.

The exported API surface is the set of macro names of the form:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These macros are intended to pair with register address definitions from the corresponding offset/header files and with AMDGPU register access helpers elsewhere in the driver.

## Macro Families and Register Coverage

The chunk begins in the middle of the thermal-monitor macro block. Lines 4519-4582 finish `THM_TMON1_RDIL5_DATA` through `THM_TMON1_RDIL15_DATA`, with bitfields for `Z`, `VALID`, and `TEMP` where visible. Because the range starts at line 4519, `THM_TMON1_RDIL5_DATA__Z_MASK` and `THM_TMON1_RDIL5_DATA__Z__SHIFT` are cross-chunk definitions immediately before this chunk.

Lines 4583-4678 define `THM_TMON1_RDIR0_DATA` through `THM_TMON1_RDIR15_DATA`. Each RDIR data register follows the same `Z`/`VALID`/`TEMP` layout:

- `Z`: mask `0x7ff`, shift `0x0`
- `VALID`: mask `0x800`, shift `0xb`
- `TEMP`: mask `0xfff000`, shift `0xc`

Lines 4679-4706 add internal temperature monitor data, debug, and status fields:

- `THM_TMON0_INT_DATA` and `THM_TMON1_INT_DATA` reuse the `Z`/`VALID`/`TEMP` layout.
- `THM_TMON0_DEBUG` and `THM_TMON1_DEBUG` expose `DEBUG_RDI` and `DEBUG_Z`.
- `THM_TMON0_STATUS` and `THM_TMON1_STATUS` expose `CURRENT_RDI` and `MEAS_DONE`.

Lines 4707-4786 describe general power-management and profile-index control:

- `GENERAL_PWRMGT` includes global/static PM enables, thermal-protection control, low-voltage ACPI bits, voltage power management, GPU counter state bits, ACPI D3 VID, dynamic spread spectrum enable, and spare fields.
- `CNB_PWRMGT_CNTL` covers GNB slow mode, force NB power state, DPM enable, and spare bits.
- `SCLK_PWRMGT_CNTL` covers SCLK power management off, busy/SCLK counter resets, dynamic light sleep, automatic pulse skip, light sleep counter, and dynamic PM enable.
- `TARGET_AND_CURRENT_PROFILE_INDEX` packs target/current state plus current/target MCLK, SCLK, and LCLK indices.
- `PWR_PCC_CONTROL` and `PWR_PCC_GPIO_SELECT` expose PCC polarity and a full-width GPIO select field.

Lines 4787-5282 define eight nearly identical frequency-transition voting registers, `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`. Each register provides one-bit enable fields for blocks voting on frequency throttling, including `BIF`, `HDP`, `ROM`, `IH_SEM`, `PDMA`, `DRM`, `IDCT`, `ACP`, `SDMA`, `UVD`, `VCE`, `DC_AZ`, `SAM`, `AVP`, `GRBM_0` through `GRBM_15`, and `RLC`. Each field has a mask and shift pair. The last bit used is `RLC_FREQ_THROTTLING_VOTE_EN` at shift `0x1e`; bit 31 is not represented in these macros.

Lines 5283-5312 define PLL/static-screen/display-gap/ACPI clock controls:

- `PLL_TEST_CNTL` exposes test source/reference selects, reference test count, reset, and test count.
- `CG_STATIC_SCREEN_PARAMETER` provides a static screen threshold and threshold unit.
- `CG_DISPLAY_GAP_CNTL` and `CG_DISPLAY_GAP_CNTL2` provide display gap, VBI timer count/unit/disable, display gap memory-change behavior, and VBI prediction.
- `CG_ACPI_CNTL` defines SCLK ACPI divider and SCLK change skip fields.

Lines 5313-5480 cover SCLK and LCLK deep-sleep controls:

- `SCLK_DEEP_SLEEP_CNTL` defines divider, ramp disable, hysteresis, many busy/allow mask bits, fast exit request, entry mode, and `ENABLE_DS`.
- `SCLK_DEEP_SLEEP_CNTL2` defines masks for RLC/HDP/ROM/IH/PDMA/IDCT/SDMA/DC_AZ busy signals, ACP/UVD/VCE/SAM related status, `RLC_SMU_GFXCLK_OFF`, shallow divider, and in/out cushion.
- `SCLK_DEEP_SLEEP_CNTL3` maps `GRBM_0_SMU_BUSY` through `GRBM_15_SMU_BUSY`.
- `SCLK_DEEP_SLEEP_MISC_CNTL` defines DPM and OCP deep-sleep/shallow-sleep divider controls plus OCP enable.
- `LCLK_DEEP_SLEEP_CNTL` defines divider, ramp disable, hysteresis, reserved bits, and `ENABLE_DS`.
- `LCLK_DEEP_SLEEP_CNTL2` defines LCLK deep-sleep mask bits for RFE/BIF/SMU/PCIe idle, L1/L2 IMU idle signals, wake request/ack masks, DMA active, `RLC_SMU_GFXCLK_OFF`, and reserved high bits.

Lines 5481-5594 define additional profile, ULV, clock-stretch, display timer, and VDDGFX idle fields:

- `TARGET_AND_CURRENT_PROFILE_INDEX_1` packs current/target voltage and PCIe indices for `VDDCI`, `MVDD`, `VDDC`, and `PCIE`.
- `CG_ULV_PARAMETER` exposes ULV threshold and threshold unit.
- `SCLK_MIN_DIV` exposes fractional and integer divider values.
- `PWR_CKS_ENABLE` and `PWR_CKS_CNTL` define clock-stretch enable/reset/static-enable plus bypass, PCC enable, temperature compensation, stretch amount, sample size, wait cycles, low-frequency behavior, LDO reference/ready count, and debug bus select.
- `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER_DEBUG`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER2_DEBUG`, and `PWR_DISP_TIMER_CONTROL2` define display timer interrupt count, enable/disable/mask/status-ack/type/mode, debug run/status fields, and pulse width.
- `VDDGFX_IDLE_PARAMETER`, `VDDGFX_IDLE_CONTROL`, and `VDDGFX_IDLE_EXIT` define VDDGFX idle thresholds, enable/detect/force-exit/state bits, and a BIF exit request bit.

Lines 5595-5654 cover LCAC monitor/control registers:

- `LCAC_MC0_CNTL` through `LCAC_MC3_CNTL` each expose enable, threshold, block ID, and signal ID.
- `LCAC_MC0_OVR_SEL` through `LCAC_MC3_OVR_SEL` and matching `OVR_VAL` registers expose full-width override select/value fields.
- `LCAC_CPL_CNTL`, `LCAC_CPL_OVR_SEL`, and `LCAC_CPL_OVR_VAL` repeat the enable/threshold/block/signal and full-width override shape for CPL.

Lines 5655-5836 define ROM and page-mirror fields, ending with current power-gating status bits:

- `ROM_SMC_IND_INDEX` and `ROM_SMC_IND_DATA` are full-width indirect address/data fields.
- `ROM_CNTL` defines serial clock overwrite, ROM clock gating, CSB-to-SCK setup/hold timing, and SCK prescalers for reference and crystal clocks.
- `PAGE_MIRROR_CNTL` defines base address, invalidate, enable, and usage fields.
- `ROM_STATUS` exposes `ROM_BUSY`.
- `CGTT_ROM_CLK_CTRL0` defines ROM clock-gating delay, hysteresis, and soft overrides.
- `ROM_INDEX`, `ROM_DATA`, and `ROM_START` define ROM access index/data/start fields.
- `ROM_SW_CNTL`, `ROM_SW_STATUS`, and `ROM_SW_COMMAND` define software ROM command sizing, return-data enable, completion status, instruction, and address fields.
- `ROM_SW_DATA_1` through `ROM_SW_DATA_64` define full-width data payload registers.
- `CURRENT_PG_STATUS` exposes `VCE_PG_STATUS` and `UVD_PG_STATUS` masks. These two masks do not have matching `__SHIFT` macros in this chunk.

## Control Flow

There is no executable control flow. The only preprocessing control visible is the terminating `#endif`, which closes the file-level include guard opened earlier in the header. All operational behavior is external: C source files include this header, combine these masks/shifts with register values, and perform register reads, writes, or read-modify-write sequences.

The effective usage pattern is:

1. Read or prepare a 32-bit SMU register value.
2. Clear or extract a field with `<REGISTER>__<FIELD>_MASK`.
3. Shift field values with `<REGISTER>__<FIELD>__SHIFT`.
4. Write the updated register value through AMDGPU/SMU register access code.

## State

The chunk defines no C storage and mutates no runtime state by itself. It describes hardware state layouts for SMU, clock/power management, thermal monitor, display timer, LCAC, ROM, and power-gating registers. Runtime state changes occur only when other code uses these constants to access MMIO/SMU registers.

Important state encoded by the macros includes:

- Thermal monitor samples and validity flags.
- Global power-management enable/disable and thermal protection bits.
- DPM/profile index state for clocks, voltages, and PCIe.
- Frequency throttling votes per functional block.
- SCLK/LCLK deep-sleep entry conditions and busy masks.
- ULV, VDDGFX idle, clock-stretch, and display timer control.
- ROM software command state and payload registers.
- VCE/UVD current power-gating status bits.

## Dependencies

This header depends only on the C preprocessor. It has no includes in this chunk and no type dependencies here.

Consumers depend on naming consistency between this mask header and companion ASIC register headers that provide the register addresses for the same `SMU_7_1_2` block. The field constants are also implicitly dependent on AMDGPU register helper conventions that expect mask/shift pairs for packing and extracting bitfields.

The hardware dependency is strong: every numeric mask and shift must match the SMU 7.1.2 register specification. The macros are part of a hardware ABI between the kernel driver and the GPU/SMU register map.

## Risks and Correctness Notes

- Off-by-one or wrong-width masks in this file can silently program the wrong hardware bits, affecting power management, thermal readings, deep-sleep entry, ROM access, or power-gating status.
- The chunk starts mid-register for `THM_TMON1_RDIL5_DATA`; its `VALID` and `TEMP` macros are present here but its `Z` macros are just before the requested range.
- Several field names include a doubled `MASK_MASK` pattern, such as `SCLK_DEEP_SLEEP_CNTL__SCLK_RUNNING_MASK_MASK`. This appears intentional because the hardware field name itself ends in `_MASK`; consumers must use the exact generated macro spelling.
- `PWR_CKS_ENABLE__masterReset_*`, `PWR_CKS_ENABLE__staticEnable_*`, and `PWR_CKS_CNTL__CKS_PCCEnable_*` use mixed-case field names unlike most all-caps macros. Renaming for style would break generated-header compatibility.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` lack visible `__SHIFT` definitions. Consumers may rely only on mask tests, or the shift definitions may be absent from the generated source.
- The repeated `CG_FREQ_TRAN_VOTING_0` through `_7` and `ROM_SW_DATA_1` through `_64` blocks are mechanically patterned. Manual edits in these ranges are high risk because a single inconsistent mask/shift can be hard to notice during review.

## Unresolved Cross-Chunk References

- The opening include guard and file-level provenance/comments are outside this chunk.
- Register address definitions are outside this file or earlier/later companion headers; this chunk only defines field masks and shifts.
- Earlier chunks define the beginning of the `THM_TMON1_RDIL*` series and the missing `THM_TMON1_RDIL5_DATA__Z_*` pair.
- Any actual code that interprets `CURRENT_PG_STATUS`, ROM software commands, LCAC monitor fields, or deep-sleep masks is outside this chunk and must be researched in AMDGPU/SMU source files that include this header.

