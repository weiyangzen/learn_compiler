# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6e8c6a0cfc59_0001: lines 1-4584
- chunk_ff08e92acb70_0002: lines 4585-5648

## Synthesized Findings

### chunk_6e8c6a0cfc59_0001 lines 1-4584

# Chunk Research: chunk_6e8c6a0cfc59_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`
Line range: 1-4584

## Scope

This chunk is the first 4,584 lines of the generated AMD SMU 7.1.0 register bitfield mask header. It contains only comments, an include guard, and `#define` constants for register field masks and field shifts. There are no C functions, structs, enums, executable statements, or local variables in this chunk.

The chunk ends in the middle of the `GENERAL_PWRMGT` register field group: `GENERAL_PWRMGT__GPU_COUNTER_ACPI_MASK` and `GENERAL_PWRMGT__GPU_COUNTER_ACPI__SHIFT` are present at lines 4583-4584, while additional `GENERAL_PWRMGT` fields continue after this chunk.

## API Surface

The public API is a flat macro namespace following this pattern:

- `<REGISTER>__<FIELD>_MASK`: bit mask for the field within a 32-bit register value.
- `<REGISTER>__<FIELD>__SHIFT`: right/left shift count for extracting or constructing the field.

The include guard is `SMU_7_1_0_SH_MASK_H`. The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_d.h`, which supplies `mm*` and `ix*` register address macros. This header supplies the bit layout only.

Major macro groups in this chunk:

- Lines 27-301: clock, PLL, clock-pin, thermal clock, miscellaneous clock, and GCK ADFS/DFS masks. Includes `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, spread-spectrum fields, and clock test/bypass controls.
- Lines 303-449: SMC indirect-address/data windows, message/response/mailbox argument registers, reset and clock-control fields, scratch/status, and firmware boot/readback fields.
- Lines 451-619: GPIO pad data, mask, enable, pinstrap, interrupt status/ack/enable/type/polarity, receiver, pull-up, and pull-down bitfields.
- Lines 621-789: SMU indirect windows, RCU event/control fields, chip configuration fuses, SMU miscellaneous fuses, SCLK VID fuses, GIO/IOC fuses, test efuse fields, ID straps, and fuse controller presence.
- Lines 791-817: SMU PLL operation frequency, SMU status, firmware load/progress fields, input-data start address, and efuse data.
- Lines 819-2593: `DPM_TABLE_1` through `DPM_TABLE_506`, modeling the SMU firmware DPM table as individual 32-bit register slots with packed fields.
- Lines 2595-2665: firmware flags, TDC status/current/VRM limit fields, feature enable/forced-status bits, and entity temperature.
- Lines 2667-3241: `MCARB_DRAM_TIMING_TABLE_1` through `_144`, covering memory arbitration DRAM timing entries and packed burst/padding fields.
- Lines 3241-3503: `MC_REGISTERS_TABLE_1` through `_113`, covering memory-controller register table metadata, addresses, and values.
- Lines 3505-3539: `FAN_TABLE_1` through `_9`, covering fan temperature thresholds, slopes, hysteresis, PWM/current values, refresh period, source, and maximum duty.
- Lines 3541-3625: `SOFT_REGISTERS_TABLE_1` through `_30`, covering SMU soft registers for reference clocks, timers, feature enables, display gaps/configuration, average activity, enabled-level bitmaps, log addresses, ULV counters, and reserved slots.
- Lines 3625-3763: `PM_FUSES_1` through `_19`, covering BAPM, VID, load-line, TDC, LPML, fuzzy fan, and leakage fuse fields.
- Lines 3763-4017: `SMU_PM_STATUS_0` through `_127`, each exposing a full 32-bit `DATA` field.
- Lines 4019-4095: thermal interrupt enable/control/status, thermal control/status, thermal interrupt threshold/mask fields, and multi-thermal status fields.
- Lines 4097-4135: fan duty-output and tachometer control/status fields.
- Lines 4137-4564: thermal monitor strap, TMON0/TMON1 RDIL/RDIR/interrupt/debug data fields. These repeat the same `Z`, `VALID`, and `TEMP` field layout across many sensor/result registers.
- Lines 4565-4584: beginning of `GENERAL_PWRMGT` fields, including global power management enable, static PM enable, thermal protection disable/type, SMIO index, ACPI low-voltage bits, voltage power management enable, spare bit 11, and GPU counter ACPI.

## Control Flow

There is no executable control flow in this chunk. Control flow is indirect: driver code includes this header and uses the macros to compose read/modify/write sequences against MMIO or SMU indirect registers.

Typical downstream patterns visible in the repository include:

- `WREG32_P(mmGENERAL_PWRMGT, value, mask)` in legacy DPM code for direct register updates.
- `RREG32_SMC(ixGENERAL_PWRMGT)` and `WREG32_SMC(ixGENERAL_PWRMGT, value)` for SMC indirect reads and writes.
- `PHM_WRITE_INDIRECT_FIELD(..., CGS_IND_REG__SMC, REGISTER, FIELD, value)` in PowerPlay SMU7/CI code, which depends on these `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
- Thermal setup code writes temperature thresholds by shifting values with `CG_THERMAL_INT_CTRL__DIG_THERM_INTH__SHIFT`, `CG_THERMAL_INT_CTRL__DIG_THERM_INTL__SHIFT`, or `CG_THERMAL_CTRL__DIG_THERM_DPM__SHIFT` and masking with the matching field masks.

Because the header has no helpers of its own, all ordering, polling, locking, and error handling belongs to the caller and to the register access helpers.

## State Model

This file does not allocate or mutate software state. It describes hardware and SMU firmware state locations as constants:

- Clock and PLL state: divider, bypass, reset, power-on, mux, spread-spectrum, and test fields.
- SMC mailbox state: message, response, argument, indirect-index/data, scratch, firmware progress, and status fields.
- GPIO state: pad input/output/mask/enable, pinstraps, interrupt status, interrupt acknowledge, interrupt configuration, pull-up/down, and external trigger fields.
- Fuse/strap state: read-only or board/ASIC configuration such as disable bits, revision IDs, VID values, repair controls, and feature availability.
- DPM policy state: PID controller parameters, voltage tables, graphics/memory/link/UVD/VCE/ACP/SAMU levels, boot levels, intervals, temperature limits, SMIO table entries, BAPM coefficients, and boot voltage values.
- Firmware/feature state: interrupt flags, TDC status and limits, feature status flags, and entity temperature.
- Memory timing state: DRAM timing table and memory-controller table entries used by firmware or driver setup.
- Thermal/fan state: thresholds, interrupt masks/status, PWM/tachometer controls, thermal monitor readings, and strap/debug fields.
- Power-management state: the first part of `GENERAL_PWRMGT`, including global/static PM, thermal protection, low-voltage ACPI, and voltage PM controls.

Several groups represent packed firmware tables rather than ordinary standalone registers. The `DPM_TABLE_*`, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `FAN_TABLE_*`, and `SOFT_REGISTERS_TABLE_*` macros are meaningful only when paired with the corresponding SMU firmware memory/register map and the addresses in `smu_7_1_0_d.h`.

## Dependencies

Direct dependencies:

- C preprocessor support for `#define` and include guards.
- Consumers must include or otherwise know register addresses from `smu_7_1_0_d.h`; this mask header alone cannot address hardware.
- Consumers often depend on AMDGPU register helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_P`, `RREG32_SMC`, `WREG32_SMC`, and PowerPlay `PHM_*_INDIRECT_FIELD` helpers. Those helpers construct the macro names from register and field tokens, so spelling is part of the API.

External semantic dependencies:

- SMU 7.1.0 hardware register layout.
- SMU firmware table ABI for DPM, soft registers, fan table, PM fuses, and status tables.
- ASIC family-specific access path selection: some registers use direct `mm*` addresses, while many use indirect `ix*` addresses via SMC access helpers.

## Risks

- Macro spelling is ABI-like inside the driver. Changing register or field token names can silently break token-pasting helpers such as `REG_GET_FIELD` and `PHM_WRITE_INDIRECT_FIELD`.
- Mask/shift mismatches would produce invalid hardware writes. This is high risk for clock/PLL, voltage, thermal, fuse, and power-management fields.
- Several field names contain `MASK` as part of the hardware field name, producing identifiers such as `CG_THERMAL_INT_CTRL__THERM_INTH_MASK_MASK`. This is intentional but easy to mishandle in tooling that strips suffixes naively.
- Full-width fields use `0xffffffff` with shift `0x0`; callers must avoid extra shifting or signed interpretation.
- Many table registers are generated as sequential numbered slots. Off-by-one mistakes in the companion address header or in table-structure assumptions would map values to the wrong firmware ABI field.
- The chunk boundary splits `GENERAL_PWRMGT`. A per-file summary must merge this chunk with the following chunk before treating `GENERAL_PWRMGT` coverage as complete.
- Reserved and spare fields are exposed as writable-looking masks. Callers should preserve reserved bits unless hardware documentation explicitly says they are safe to modify.
- Thermal fields encode temperatures in hardware-specific units and offsets; for example downstream code applies an offset before writing `CG_THERMAL_INT_CTRL` thresholds. The masks do not document units.

## Unresolved Cross-Chunk References

- `GENERAL_PWRMGT` continues after line 4584. Fields beginning with `GENERAL_PWRMGT__GPU_COUNTER_CLK_MASK` and later power-management bits are outside this chunk.
- The file continues after this chunk with additional power-management, frequency-transition voting, deep-sleep, LCAC, and ROM-related masks; those are needed for a complete per-file report.
- The matching register address definitions for every macro in this chunk are in `smu_7_1_0_d.h`, not here.
- Enumerated values for some bitfields may live in `smu_7_1_0_enum.h`; this chunk only provides bit positions and masks.
- Consumer behavior is distributed across legacy DPM, PowerPlay SMU7/CI, and AMDGPU ASIC code. This chunk does not define which fields are read-only, write-only, write-one-to-clear, or require sequencing delays.


### chunk_ff08e92acb70_0002 lines 4585-5648

# Chunk Research: chunk_ff08e92acb70_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`
Line range: 4585-5648

## Scope

This chunk is the final segment of a generated AMD SMU 7.1.0 ASIC register shift/mask header. It contains only C preprocessor `#define` constants for hardware register bitfields. There are no functions, structs, enums, storage definitions, inline helpers, or runtime statements in this range.

The range starts in the middle of `GENERAL_PWRMGT` bitfield definitions, covers SMU power-management, clock-gating, deep-sleep, LCAC, and ROM-access register masks, then closes the file include guard at line 5648.

## APIs And Exported Surface

- The exported API is the macro namespace itself. Each field is represented as a pair of constants: a bit mask ending in `_MASK` and a bit offset ending in `__SHIFT`.
- Consumers use these macros to compose, isolate, or decode SMU 7.1.0 register fields. This header supplies field layout only; register addresses are expected from the matching SMU 7.1.0 offset header.
- Power-management prefixes visible here include `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, `SCLK_PWRMGT_CNTL`, `TARGET_AND_CURRENT_PROFILE_INDEX`, `TARGET_AND_CURRENT_PROFILE_INDEX_1`, `CG_ULV_PARAMETER`, and `SCLK_MIN_DIV`.
- Clock-gating and transition-voting prefixes include `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`, `PLL_TEST_CNTL`, `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, `CG_DISPLAY_GAP_CNTL2`, `CG_ACPI_CNTL`, and `CGTT_ROM_CLK_CTRL0`.
- Deep-sleep prefixes include `SCLK_DEEP_SLEEP_CNTL`, `SCLK_DEEP_SLEEP_CNTL2`, `SCLK_DEEP_SLEEP_CNTL3`, `SCLK_DEEP_SLEEP_MISC_CNTL`, `LCLK_DEEP_SLEEP_CNTL`, and `LCLK_DEEP_SLEEP_CNTL2`.
- LCAC prefixes include repeated counter/control families for `LCAC_SX0`, `LCAC_MC0` through `LCAC_MC3`, and `LCAC_CPL`, each with control, override select, and override value fields.
- ROM access prefixes include `ROM_SMC_IND_INDEX`, `ROM_SMC_IND_DATA`, `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.

## Register Families In This Chunk

- Lines 4585-4600 finish `GENERAL_PWRMGT` with GPU counter clock/off/interface-off controls, ACPI D3 voltage ID bits, dynamic spread-spectrum enable, and spare fields. Earlier fields for this register are outside the chunk.
- Lines 4601-4660 define `CNB_PWRMGT_CNTL` and `SCLK_PWRMGT_CNTL` fields controlling northbridge slow modes, DPM enable, SCLK power-management disable/low-power modes, graphics clock force/request/off bits, dynamic light sleep, DPM dynamic power-down, voltage update, forced PM interrupts, and graphics voltage-change controls.
- Lines 4661-4676 and 5371-5386 expose current/target profile indexes for performance states and clocks: target/current state, MCLK/SCLK/LCLK indexes, then VDDCI/MVDD/VDDC/PCIE indexes.
- Lines 4677-5172 define eight mechanically repeated `CG_FREQ_TRAN_VOTING_N` registers. Each instance exposes one-bit frequency-throttling vote enables for BIF, HDP, ROM, IH semaphore, PDMA, DRM, IDCT, ACP, SDMA, UVD, VCE, DC/AZ, SAM, AVP, GRBM 0-15, and RLC.
- Lines 5173-5202 cover PLL test controls, static-screen threshold parameters, display-gap and VBI timing/prediction controls, and ACPI SCLK divider/change-skip fields.
- Lines 5203-5314 define SCLK deep-sleep controls: divider, ramp, hysteresis, busy/allow masks for multiple blocks, deep-sleep enable, shallow divider, in/out cushion, GRBM 0-15 SMU busy masks, and DPM/OCP deep-sleep or shallow-sleep divider fields.
- Lines 5315-5370 define LCLK deep-sleep controls: divider, ramp, hysteresis, enable, PCIe/L1/L2/ORB idle masks, wake/ack masks, DMA active, SMU/SCLK/RLC-related masks, and reserved upper bits.
- Lines 5387-5394 provide ultra-low-voltage threshold/unit fields and the minimum SCLK fractional/integer divider fields.
- Lines 5395-5466 define LCAC counter/control blocks. `SX0`, `MC0`-`MC3`, and `CPL` each have enable, threshold, block ID, signal ID, full-register override select, and full-register override value fields.
- Lines 5467-5646 define ROM and ROM software-command access fields: indirect SMC address/data, ROM clocking/timing controls, page mirror controls, busy/done status, index/data/start registers, command/data sizes, return-data enable, command instruction/address, and 64 full-width software data registers.
- Line 5648 closes `SMU_7_1_0_SH_MASK_H`.

## Control Flow

There is no runtime control flow. The only behavior is compile-time macro substitution by the C preprocessor.

The visible ordering is generated register order. Related register families are grouped by prefix, and repeated blocks have identical field layouts with only the register instance suffix changing, such as `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7` or `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.

## State And Data Effects

- This chunk defines no state and performs no I/O by itself.
- The constants describe hardware state layout for SMU-controlled power, clocks, voltage profile indexes, deep sleep, LCAC activity counters, and ROM command/data windows.
- Single-bit fields generally represent enable, force, request, busy-mask, status, or mode flags. Examples include SCLK/graphics-clock force controls, DPM enables, deep-sleep enables, ROM busy/done bits, clock-gating enable, and LCAC enable bits.
- Multi-bit fields describe indexes, counters, thresholds, dividers, hysteresis values, timing values, command/data sizes, and address ranges.
- Several fields intentionally cover the full 32-bit register, notably LCAC override select/value registers, ROM SMC indirect data, ROM data, and every `ROM_SW_DATA_N` register.

## Dependencies

- The chunk depends only on the C preprocessor syntactically, but its semantic correctness depends on the SMU 7.1.0 hardware register specification or generator.
- Actual register access requires matching address definitions from the corresponding SMU 7.1.0 offset header; this `_sh_mask.h` file does not identify MMIO addresses.
- Downstream AMDGPU code must combine these constants with register read/write helpers and the usual mask/shift operations.
- The repeated macro naming convention is part of AMD's generated ASIC register API. Tools or code that pattern-match `__SHIFT` and `_MASK` names rely on these names remaining stable.

## Risks And Failure Modes

- Manual edits are high risk. A wrong mask or shift can silently program the wrong hardware bits, especially in power, voltage, deep-sleep, or ROM-command paths.
- The range starts mid-register at `GENERAL_PWRMGT`; a per-file or per-register analysis needs the preceding chunk for the lower-order `GENERAL_PWRMGT` fields.
- Many field names contain `MASK` as part of the hardware field name, then also use the generated `_MASK` suffix, producing identifiers such as `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`. Consumers must distinguish the hardware field name from the generated mask suffix.
- Repeated vote registers and ROM data registers are easy to mis-index. Accidentally using `CG_FREQ_TRAN_VOTING_5` instead of `_6`, or `ROM_SW_DATA_31` instead of `_32`, would compile cleanly but target the wrong register field.
- Reserved and spare fields are exposed as masks. Driver code should avoid treating them as normal programmable policy bits unless the hardware specification explicitly permits it.
- Access semantics are not encoded. The macros do not say whether a field is read-only, write-one-to-clear, sticky, destructive-on-read, or requires sequencing with firmware/SMU state.
- ROM command/data fields are especially sequencing-sensitive in likely consumers: command size, return-data enable, command address, data windows, and done/busy status must be coordinated outside this header.

## Unresolved Cross-Chunk References

- Lines before 4585 are needed to complete `GENERAL_PWRMGT` and to understand the immediately preceding thermal-monitoring register family.
- The matching register offsets are outside this chunk, likely in the companion SMU 7.1.0 offset header.
- Include guard opening, file provenance, generator comments, and earlier macro families are outside this chunk.
- Higher-level call sites that use these masks for DPM, clock-gating, deep sleep, LCAC, and ROM access are outside this header. This segment only exposes bitfield constants.
- The file ends in this chunk at line 5648, so there are no later source lines for additional register definitions after `ROM_SW_DATA_64`.

