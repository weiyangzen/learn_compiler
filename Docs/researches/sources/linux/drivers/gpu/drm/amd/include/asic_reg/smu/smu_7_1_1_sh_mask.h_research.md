# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7e653fbb629d_0001: lines 1-4455
- chunk_75d976520d22_0002: lines 4456-4866

## Synthesized Findings

### chunk_7e653fbb629d_0001 lines 1-4455

# Chunk Research: chunk_7e653fbb629d_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`
Line range: 1-4455

## Scope

This chunk is the opening and majority slice of the generated SMU 7.1.1 register shift/mask header. It starts with the AMD MIT-style license, opens the `SMU_7_1_1_SH_MASK_H` include guard, and defines C preprocessor constants for bit masks and bit shifts used to pack and unpack fields in SMU, clock, power-management, thermal, ROM, fuse, GPIO, and firmware table registers.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or local storage. Within lines 1-4455 there are 4,430 `#define` lines, including 2,215 `*_MASK` definitions and 2,214 `*__SHIFT` definitions. The one-count mismatch is caused by the chunk ending at `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE_MASK`; its matching shift macro is on the next line outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Mask macros hold raw register bit masks, such as `CG_DCLK_CNTL__DCLK_DIVIDER_MASK 0x7f`, `SMC_IND_ACCESS_CNTL__AUTO_INCREMENT_IND_0_MASK 0x1`, `FEATURE_STATUS__SCLK_DPM_ON_MASK 0x1`, and `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE_MASK 0x2000000`.
- Shift macros hold the corresponding right-shift amount for the field, such as `CG_DCLK_CNTL__DCLK_DIVIDER__SHIFT 0x0`, `CG_SPLL_FUNC_CNTL__SPLL_REF_DIV__SHIFT 0x5`, and `FEATURE_STATUS__VOLTAGE_CONTROLLER_ON__SHIFT 0xd`.
- Many whole-register fields use mask `0xffffffff` and shift `0x0`; these represent table entries, data ports, status data words, message arguments, SRAM/firmware words, or indirect data registers.

Major visible register families include:

- SMU indirect access and messaging: `GCK_SMC_IND_*`, `SMC_IND_*`, `SMU_IND_*`, `SMU_SMC_IND_*`, `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `SMC_SYSCON_*`, `SMU_FIRMWARE`, `SMU_STATUS`, `SMU_INPUT_DATA`, and `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`.
- Clock and PLL controls: `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_BYPASSCLK_SEL`, clock-pin controls, PLL test controls, ADFS bypass controls, ACPI/deep-sleep dividers, and frequency-transition voting registers.
- GPIO and pad interrupt controls: `GPIOPAD_SW_INT_STAT`, `GPIOPAD_STRENGTH`, `GPIOPAD_MASK`, `GPIOPAD_A`, `GPIOPAD_EN`, `GPIOPAD_Y`, `GPIOPAD_PINSTRAPS`, GPIO interrupt status/ack/enable/type/polarity, external trigger control, receiver select, and pull-up/pull-down enables.
- Reset, fuse, strap, and harvest state: `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, `CC_GIO_*_FUSES`, `CC_SMU_TST_EFUSE1_MISC`, `CC_TST_ID_STRAPS`, `CC_FCTRL_FUSES`, `CC_HARVEST_FUSES`, and `PM_FUSES_*`.
- Firmware-visible tables: `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, the large `DPM_TABLE_*` range, and `SOFT_REGISTERS_TABLE_*`. These expose packed fields for DRAM timing, register/value tables, PID controller parameters, voltage levels, graphics/memory/link DPM levels, ACPI levels, SMIO entries, thermal/power thresholds, BAPM coefficients, boot voltages, and firmware counters.
- Runtime power/thermal controls: `FIRMWARE_FLAGS`, `TDC_STATUS`, `TDC_MV_AVERAGE`, `TDC_VRM_LIMIT`, `FEATURE_STATUS`, `ENTITY_TEMPERATURES_1`, `CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `CG_FDO_CTRL*`, `CG_TACH_*`, `CC_THM_STRAPS0`, `THM_TMON0_*`, `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, `SCLK_PWRMGT_CNTL`, target/current profile indexes, ULV and VDDGFX idle controls, and display timer controls.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly through C code that uses field helpers to read, modify, and write hardware registers.

Typical consuming flow:

1. A VI/Iceland source file includes `smu_7_1_1_d.h` for register addresses and this header for field masks and shifts.
2. A field helper, such as `PHM_SET_FIELD`, `PHM_WRITE_FIELD`, `PHM_READ_INDIRECT_FIELD`, or driver-local bit manipulation, pastes a register name and field name into `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
3. The helper clears, inserts, extracts, or tests a field in a 32-bit MMIO or SMC-indirect register value.
4. The resulting value is written to a register, stored into an SMU firmware table, or used to choose the next power-management action.

Examples visible in consumers include UVD clock programming in `amdgpu/vi.c`, which clears and sets `CG_DCLK_CNTL`/`CG_ECLK_CNTL` divider fields, and `iceland_smumgr.c`, which programs SPLL fields, SMC indirect auto-increment, thermal/fan fields, DPM tables, and `FEATURE_STATUS`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to encode and decode 32-bit hardware register values and SMU firmware table words.
- Consumers can affect clock state for DCLK/VCLK/ECLK/ACLK/SCLK/LCLK, SPLL configuration, spread spectrum, bypass routing, ACPI/deep-sleep behavior, frequency-transition votes, GPIO interrupt state, firmware boot/loading state, SMC message arguments/responses, DPM tables, memory timing tables, voltage levels, thermal thresholds, fan PWM/tachometer settings, display timers, and power-gating or idle controls.
- The DPM and soft-register table masks define the binary contract between the host driver and SMU firmware. A wrong mask or shift can corrupt one table field while leaving adjacent packed fields intact enough to make the failure non-obvious.
- Repeated status/data banks such as `SMU_PM_STATUS_*`, `ROM_SW_DATA_*` outside this range, and `SMC_MESSAGE_*`/`SMC_RESP_*` are intentionally uniform 32-bit words; their numbering is part of the ABI expected by firmware and register-access helpers.

## Dependencies

- Direct local includes of this SMU 7.1.1 mask header are in `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.c`.
- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_d.h`; it supplies `mm*` and `ix*` register constants used with these masks and shifts.
- The matching enum/value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_enum.h`; it supplies named field values where generated enumerations exist.
- Consumers rely on AMDGPU and PowerPlay access helpers, including `RREG32_SMC`, `WREG32_SMC`, `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, `PHM_SET_FIELD`, `PHM_WRITE_FIELD`, `PHM_WRITE_INDIRECT_FIELD`, and `PHM_READ_INDIRECT_FIELD`.
- Neighbor generated SMU headers such as `smu_7_1_0_sh_mask.h`, `smu_7_1_2_sh_mask.h`, and `smu_7_1_3_sh_mask.h` define related ASIC variants. Some field names and bit positions match, but SMU 7.1.1 should be treated as its own hardware/firmware contract.

## Risks And Invariants

- Numeric masks and shifts must match the ASIC register specification exactly. A one-bit error can program the wrong clock divider, power state, thermal threshold, voltage field, interrupt bit, or firmware-table member.
- Macro names are API, not decoration. Token-pasting helpers depend on the exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` spelling.
- Mask/shift pairs are expected for nearly every field. This chunk ends halfway through `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE`, so range-local validation must allow that pair to continue outside the chunk.
- The generated names include fields ending in `MASK`, producing symbols like `CG_THERMAL_INT_CTRL__THERM_INTH_MASK_MASK` and `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`. These doubled `MASK` names are intentional generated identifiers and should not be normalized manually.
- Many tables use dense numeric suffixes. Reordering, renumbering, or deleting an apparently reserved `DPM_TABLE_*`, `MC_REGISTERS_TABLE_*`, `PM_FUSES_*`, or `SMU_PM_STATUS_*` macro can break firmware-facing layout assumptions.
- Full-word `0xffffffff` fields are not redundant; they define table or data-port words that helpers may still address by generated field name.
- This range opens the include guard but does not close it. The closing `#endif` is outside the requested chunk at the end of the full file.

## Unresolved Cross-Chunk References

- Lines after 4455 contain the rest of `PWR_DISP_TIMER_5_CONTROL`, display timers 6-15, `PWR_DISP_TIMER_CONTROL2`, VDDGFX idle controls, LCAC monitor controls, ROM indirect/control/status/index/data/software-transfer fields, power-gating status fields, and the closing include guard.
- The exact register addresses for all fields are outside this chunk in `smu_7_1_1_d.h`.
- Named enumerated values for some fields are outside this chunk in `smu_7_1_1_enum.h`.
- The firmware structures corresponding to `DPM_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `MCARB_DRAM_TIMING_TABLE_*`, and `MC_REGISTERS_TABLE_*` are not defined here; this chunk only exposes their packed bit layouts.
- Runtime sequencing rules for safe clock, PLL, thermal, voltage, and firmware-table updates live in consumers such as `vi.c`, `iceland_smumgr.c`, and broader PowerPlay/SMU code, not in this generated header.


### chunk_75d976520d22_0002 lines 4456-4866

# Chunk Research: chunk_75d976520d22_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`
Line range: 4456-4866

## Scope

This chunk is the terminal section of the SMU 7.1.1 register shift/mask header used by the AMD DRM driver. It contains only C preprocessor register-field constants and the closing `#endif` for the `SMU_7_1_1_SH_MASK_H` include guard. There are no functions, types, storage definitions, or inline helpers in this range.

The visible definitions cover the tail of the display power timer fields, VDDGFX idle detection and exit fields, LCAC monitor/control fields, ROM/ROM software-access fields, and current video-engine power-gating status masks.

## APIs and Exports

The exported API surface is a collection of `#define` constants following AMD's generated ASIC-register naming convention:

- `REGISTER__FIELD_MASK`: mask bits for a hardware register field.
- `REGISTER__FIELD__SHIFT`: shift count for the same field.

Visible macro families:

- `PWR_DISP_TIMER_5_CONTROL__*` through `PWR_DISP_TIMER_15_CONTROL__*`: display timer interrupt count, enable, running, mask, status, acknowledge, and interrupt bits. Line 4456 starts inside the `PWR_DISP_TIMER_5_CONTROL` family; its earlier count and enable-mask definitions are outside this chunk.
- `PWR_DISP_TIMER_CONTROL2__DISP_TIMER_PULSE_WIDTH_*`: pulse-width field for display timer control.
- `VDDGFX_IDLE_PARAMETER__*`, `VDDGFX_IDLE_CONTROL__*`, and `VDDGFX_IDLE_EXIT__*`: threshold, unit, enable/detect/state/forced-exit, and BIF exit request bits for VDDGFX idle handling.
- `LCAC_MC0_*` through `LCAC_MC3_*` and `LCAC_CPL_*`: limit/current activity counter or monitor-control fields with enable, threshold, block ID, signal ID, and override select/value registers.
- `ROM_SMC_IND_INDEX__*` and `ROM_SMC_IND_DATA__*`: full-width indirect ROM SMC index/data fields.
- `ROM_CNTL__*`, `ROM_STATUS__*`, `CGTT_ROM_CLK_CTRL0__*`, `ROM_INDEX__*`, `ROM_DATA__*`, and `ROM_START__*`: ROM clocking, chip-select timing, busy status, clock-gating timing/overrides, index/data, and start-address fields.
- `PAGE_MIRROR_CNTL__*`: page mirror base address, invalidate, enable, and usage fields.
- `ROM_SW_CNTL__*`, `ROM_SW_STATUS__*`, `ROM_SW_COMMAND__*`, and `ROM_SW_DATA_1__*` through `ROM_SW_DATA_64__*`: software ROM command size/data-size/return-data control, completion status, command instruction/address split, and 64 full-width data registers.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`: video codec engine power-gating status bits.

Consumers pair these masks with register address macros from companion `_d.h` files, such as `smu_7_1_1_d.h` definitions for `ixPWR_DISP_TIMER_*`, `ixVDDGFX_IDLE_CONTROL`, `ixLCAC_MC0_CNTL`, `ixROM_SW_COMMAND`, and `ixCURRENT_PG_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time structure is:

1. Continue the repeated `PWR_DISP_TIMER_N_CONTROL` field schema for timers 5-15.
2. Define shared timer pulse-width and VDDGFX idle/exit fields.
3. Define repeated LCAC monitor-control and override fields for MC0-MC3 plus CPL.
4. Define ROM indirect, ROM controller, page mirror, clock-gating, index/data/start, software command/control/status, and software data-buffer fields.
5. Define current VCE/UVD power-gating status masks.
6. Close the header guard with `#endif`.

Runtime behavior is entirely determined by code that includes this header and uses the constants in MMIO/SMC register read-modify-write paths.

## State and Data Model

The chunk models hardware register state as fixed 32-bit bitfields:

- Display timer controls reserve bits 0-24 for `DISP_TIMER_INT_COUNT`, bit 25 for enable, bit 26 for running, bit 27 for interrupt mask, bit 28 for status, bit 29 for status acknowledge, and bit 30 for interrupt state. This pattern repeats for timers 6-15 and is partially visible for timer 5.
- `PWR_DISP_TIMER_CONTROL2` exposes a 10-bit pulse-width field.
- VDDGFX idle state uses a 16-bit threshold plus 4-bit threshold unit, with individual control bits for enable, detect, forced exit, and SMC idle state.
- LCAC control registers use bit 0 as enable, bits 1-16 as threshold, bits 17-21 as block ID, and bits 22-29 as signal ID. Override select/value registers are full-width.
- ROM control state includes SCK overwrite, clock gating, chip-select setup/hold timing, and prescale fields for reference and crystal clocks.
- ROM software command state splits an 8-bit instruction from a 24-bit address, and each `ROM_SW_DATA_N` register exposes a full 32-bit data field.
- Current power-gating status exposes VCE on bit 1 and UVD on bit 2.

The header does not enforce value ranges. Callers must apply the correct shifts and masks or use local helper macros where available.

## Dependencies and Integration Points

This chunk depends on the earlier part of the same header for the include guard opening, file provenance, and preceding SMU 7.1.1 register-field definitions. It depends on companion offset/address headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_d.h`, for the actual `ix*` register addresses.

Observed integration points in the AMD DRM tree include:

- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c` writes LCAC MC/CPL control registers through `cgs_write_ind_register()` and `ixLCAC_*` addresses; the constants in this chunk document the bit layout behind those literal control values.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c` and `uvd_v5_0.c` read `ixCURRENT_PG_STATUS` or APU-specific variants and test `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` before clock-gating inspection.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c` reads current power-gating state and tests `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` before VCE clock-gating inspection.
- ROM and display-timer fields are hardware ABI metadata for any SMU/ROM access paths that include this generated header together with the matching register-address header.

## Risks and Invariants

- Generated register constants are hardware ABI. Any incorrect mask or shift can silently program the wrong SMU register bits and cause power, display, ROM, or video-engine failures.
- Line 4456 begins in the middle of the `PWR_DISP_TIMER_5_CONTROL` family, so chunk-local review alone cannot validate the full timer-5 schema.
- Repeated timer and ROM data-register definitions are easy to corrupt with manual edits. Timer 5-15 fields and `ROM_SW_DATA_1` through `ROM_SW_DATA_64` should remain mechanically consistent unless hardware documentation says otherwise.
- Several full-width masks use `0xffffffff` without a `U` or `UL` suffix. In C expressions this can interact with signed integer promotion depending on the consumer expression, although these generated AMD headers commonly rely on this style.
- Multi-bit fields such as thresholds, block IDs, signal IDs, ROM timings, prescales, page mirror usage, command/data sizes, and ROM command addresses require callers to validate input width before shifting.
- Power-gating status masks are directly used as control-flow guards in video code; a mismatch between bit definitions and hardware generation can lead drivers to touch UVD/VCE registers while the block is power-gated.
- This chunk closes the include guard. Merged reports or generated replacements must preserve the terminal `#endif` placement.

## Unresolved Cross-Chunk References

- The earlier `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_COUNT_*` and `DISP_TIMER_INT_ENABLE_MASK` definitions are outside this chunk.
- Timer families 0-4 and the opening of the display timer section are outside this chunk, so complete timer symmetry must be checked in earlier chunks.
- The include guard opening, license/provenance comment, and earlier register families are outside this chunk.
- Register address definitions for the visible field macros are not in this file; they must be resolved through companion SMU 7.1.1 `_d.h` headers and any selected ASIC include path.
- The actual ROM command protocol, allowed instruction values, data count semantics, and page mirror usage meanings are not described here.
- APU-specific `ixCURRENT_PG_STATUS_APU` usage appears in consumers, but the matching address macro is not visible in this chunk for SMU 7.1.1.

