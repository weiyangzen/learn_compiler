# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f099bb40599e_0001: lines 1-2434
- chunk_1ea716be1914_0002: lines 2435-4855
- chunk_be6fd4aec907_0003: lines 4856-7302
- chunk_c81439bde7cc_0004: lines 7303-9723
- chunk_7dc99f2c92a1_0005: lines 9724-12196
- chunk_0706b90b57c9_0006: lines 12197-14655
- chunk_58c76119660f_0007: lines 14656-17095
- chunk_d2d3082a15a2_0008: lines 17096-19508
- chunk_8840763697a5_0009: lines 19509-21935
- chunk_09de8ae5318b_0010: lines 21936-24378
- chunk_51ef48120d3c_0011: lines 24379-26798
- chunk_1af340cb244a_0012: lines 26799-29278
- chunk_869d3ff72752_0013: lines 29279-31731
- chunk_7d165ddd64ab_0014: lines 31732-34173
- chunk_29b86434d083_0015: lines 34174-36583
- chunk_5fc724eff963_0016: lines 36584-39011
- chunk_091486ba31e1_0017: lines 39012-41454
- chunk_4d65c06c01b9_0018: lines 41455-43872
- chunk_adb7fb8cb796_0019: lines 43873-46363
- chunk_4d94f468c828_0020: lines 46364-48809
- chunk_81b97d507c4f_0021: lines 48810-51250
- chunk_33ed89a96f72_0022: lines 51251-53620
- chunk_9387908ccd9e_0023: lines 53621-55194

## Synthesized Findings

### chunk_f099bb40599e_0001 lines 1-2434

# Chunk Research: chunk_f099bb40599e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 1-2434

## Scope

This chunk is the opening portion of a generated AMDGPU DPCS 3.1.4 register shift/mask header. It contains the SPDX/MIT license, an include guard named `_dpcs_3_1_4_SH_MASK_HEADER`, the `dpcssys_cr0_rdpcstxcrind` address-block marker, and preprocessor constants for DPCS CR0 supervisory and lane register fields.

The chunk exposes 2,159 `#define` lines in this range: one header-guard define plus 1,083 `__SHIFT` constants and 1,075 `_MASK` constants across about 246 commented register groups. The shift/mask imbalance is expected at this boundary because the line range ends inside the `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` register definition.

## APIs And Exports

The public API is entirely preprocessor-level. Consumers include this header to get symbolic field positions and bit masks for packed MMIO register access. Naming follows:

- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>__SHIFT` for the zero-based bit offset.
- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>_MASK` for the already-positioned bit mask, usually 16-bit wide and suffixed with `L`.
- Comment-only register labels, such as `//DPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN`, delimit the following field constants but do not themselves define addresses.

The first large API group is `DPCSSYS_CR0_SUP_*` from lines 32-983. It covers shared supervisory digital and analog-facing fields: reference clock overrides, MPLLA/MPLLB divider and HDMI clock controls, PLL override inputs, spread-spectrum clocking peak and step-size fields, charge-pump fields, ASIC input mirrors, power-control state and timers, bandgap/reference power-up timing, RTUNE configuration/status, analog override outputs, and PMIX controls.

The second group starts lane-specific exports. `DPCSSYS_CR0_LANE0_*` spans lines 984-1770 and defines lane 0 ASIC override, ASIC input/output mirror, TX power-control, clock alignment, LBERT, RX statistics, and analog TX override/status fields. `DPCSSYS_CR0_LANE1_*` starts at line 1771 and continues through the chunk boundary, defining the matching lane 1 ASIC override, TX power-control, OCLA, and the beginning of RX power-control fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

- Lines 24-25 open `_dpcs_3_1_4_SH_MASK_HEADER`.
- The closing `#endif` is not visible in this chunk and must appear in a later chunk.

Operationally, control flow is delegated to including C sources or helper macros elsewhere in AMDGPU. Those users combine a register address from a paired offset/header file with these shift and mask constants to read, update, or test individual fields.

## State Model

The represented hardware state is grouped around DPCS CR0:

- Shared SUP/DIG state includes reference clock selection/enables, `REF_USE_PAD`, bandgap enable, HDMI mode, MPLLA/MPLLB dividers, PLL enable/standby/frequency/calibration, fractional-N parameters, SSC parameters, charge-pump values, prescaler and RTUNE state, MPLL power finite-state-machine status, analog override outputs, and PMIX selection.
- Lane 0 state includes TX and RX override handshakes, pstate/rate/width controls, reset/data-enable/clock-ready flags, CDR and adaptation controls, TX main/pre/post cursor fields, DCC DAC controls, TX pstate power sequencing, RX statistic counters/match controls, LBERT test pattern controls, and analog TX equalization/termination/status fields.
- Lane 1 state mirrors the lane 0 layout for most TX and ASIC controls and adds visible RX override/equalizer/CDR fields before entering RX power-control at the chunk end.

The constants are declarative. They do not store mutable software state, but incorrect values directly affect MMIO bit packing and therefore hardware state transitions in code that includes this file.

## Dependencies

This chunk has no C includes and no type/function dependencies. Its practical dependencies are external:

- A paired register-offset header, likely in the same generated ASIC register directory, supplies register addresses corresponding to the comment labels.
- AMDGPU register access helpers, commonly macro families such as field prepare/get/set helpers, consume the `__SHIFT` and `_MASK` names.
- The definitions depend on the DPCS 3.1.4 hardware specification and generated naming consistency across lanes and related headers.

The header intentionally uses only preprocessor constants, so it can be included from low-level kernel C without object-code impact.

## Risks And Edge Cases

- The file is generated and very large. Manual edits risk subtle hardware regressions because a one-bit shift or mask error can misprogram clocks, PLLs, resets, lane power, equalization, or calibration.
- This chunk contains many A/B and lane 0/lane 1 repeated patterns. Copy-generation drift is a risk: consumers may assume equivalent fields across MPLLA/MPLLB or lane 0/lane 1, but visible differences exist, especially in RX-related lane 1 definitions and pstate/timing coverage.
- Several fields are named `RESERVED`, `RESERVED_15_*`, or `NC7_0`. They are still exported as masks/shifts, but driver code should avoid writing non-reset values unless the hardware spec requires it.
- The constants are mostly 16-bit masks with `L` suffixes. Callers must use appropriate integer widths and avoid unshifted values that exceed the mask width.
- The line range ends mid-definition for `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0`: only the shifts and the first four masks are present here. Any research or validation limited to this chunk must not conclude the register is fully described.

## Unresolved Cross-Chunk References

- The closing include guard is outside this chunk.
- The rest of `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` is outside this chunk, including masks for fields after `RX_P0_ANA_CLK_EN`.
- Later lane 1 RX power-control registers and likely additional lane/register families are outside this chunk. They are needed to compare full lane 0/lane 1 symmetry and to identify whether lane 0 RX power-control appears earlier, later, or under a different generated ordering.
- Register address definitions for the commented register names are not in this file range and must be correlated with the paired offset header to connect these field APIs to actual MMIO addresses.


### chunk_1ea716be1914_0002 lines 2435-4855

# Chunk Research: chunk_1ea716be1914_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 2435-4855

## Scope

This chunk is part of a generated AMD DPCS 3.1.4 ASIC register shift/mask header. It contains preprocessor constants only: 2,158 `#define` entries grouped by `//<register>` comment markers. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The visible register groups cover the tail of lane 1 RX power-control fields, the remainder of many lane 1 RX/digital/analog field definitions, the start of lane 2 digital ASIC and TX/RX field definitions, and the beginning of lane 2 RX statistic counters. The chunk has 263 visible register markers: 143 for `DPCSSYS_CR0_LANE1...` and 120 for `DPCSSYS_CR0_LANE2...`.

## APIs And Exports

The exported API is a set of C preprocessor names consumed by AMDGPU register access code and paired with register address constants from the matching offset header. Each field generally exposes two macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually 16-bit wide with an `L` suffix.

The chunk starts with only mask definitions for the already-open `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` register. Its earlier shift definitions and first masks are outside this chunk. From line 2443 onward, most register groups include both shift and mask macros.

Major exported groups visible here include:

- Lane 1 RX power control: `RX_PSTATE_P0S`, `RX_PSTATE_P1`, `RX_PSTATE_P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- Lane 1 RX VCO calibration/status: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` and `_1`, and `RX_VCO_STAT_0` through `_2`.
- Lane 1 RX CDR/DPLL/LBERT/alignment: `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and frequency-bound registers.
- Lane 1 RX adaptation/statistics: `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/status controls, DFE/CTLE/VGA status, slicer controls, DAC selection, CR bank address/data, statistic match/control/counter fields, and statistic stop controls.
- Lane 1 MPHY and analog override/status groups: `DIG_MPHY_RX_*`, `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `DIG_ANA_STATUS_*`, signal detect, TX DCC DAC overrides, and direct `ANA_TX_*`/`ANA_RX_*` registers.
- Lane 2 digital ASIC interface groups: lane, TX, RX, RX EQ, RX CDR/VCO ASIC input/output and override fields, including request/acknowledge, power state, rate, width, low-power detect, termination, inversion, adaptation, DFE/VGA/CTLE, VCO load, and OCLA fields.
- Lane 2 TX power/control groups: `TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, DCC CR-bank/DAC fields, TX clock align, and TX LBERT.
- Lane 2 RX power/calibration/statistics groups: RX PSTATE, power-up timing, VCO calibration/status, CDR/DPLL/LBERT/alignment, adaptation status/configuration, and statistic controls through `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_4`.

## Control Flow

There is no runtime control flow in this chunk. The practical compile-time flow is naming and substitution:

1. Consumer code includes this header, usually alongside the corresponding DPCS 3.1.4 offset header.
2. Call sites combine a register address macro with these field shift/mask macros.
3. Register-helper macros or inline code use the mask and shift constants to compose writes or decode reads.

Within each register block, the generator orders all `__SHIFT` definitions first, followed by all `_MASK` definitions. Adjacent same-lane blocks form hardware-programming sequences conceptually, but this file does not enforce any order.

## State And Data Model

The "state" represented here is hardware register bit layout, not software memory state. Most masks are 16-bit fields, with common patterns such as:

- Single-bit enables or resets: `*_EN_MASK`, `*_RST_MASK`, `*_OVRD_EN_MASK`, `*_DONE_MASK`, `*_START_MASK`.
- Multi-bit values: `*_TIME_MASK`, `*_CNT_MASK`, `*_CODE_MASK`, `*_SEL_MASK`, `*_GAIN_MASK`, `*_FREQ_TUNE_MASK`, `*_LD_VAL_MASK`.
- Reserved regions: `RESERVED_*_MASK` and matching shifts. These should be preserved during read-modify-write sequences unless hardware documentation says otherwise.

Lane 1 and lane 2 definitions mirror many RX power, VCO, CDR, DPLL, adaptation, and statistic blocks. Lane 2 additionally begins with digital ASIC override/input/output groups and TX power-control groups before entering its RX groups. The repeated field layout implies shared hardware IP templates instantiated per lane.

## Dependencies

This chunk depends on surrounding generated header conventions:

- The matching offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` provide register addresses. This chunk only provides bit positions and masks.
- Consumer code must use AMDGPU register access helpers or equivalent bitfield helpers correctly; these macros do not type-check field values or enforce reserved-bit handling.
- The file-level include guard, license/header metadata, and earlier/later register groups are outside this chunk.
- Naming consistency with other ASIC versions and neighboring lane blocks is important because consumers often select register families by ASIC generation and lane.

## Risks

- The chunk begins mid-register at line 2435. A tool reading only this chunk would see masks for `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` but miss that register's shift macros and first masks from lines 2418-2434.
- The chunk ends on the marker for `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` without its definitions. A chunk-local parser may incorrectly treat the marker as an empty register unless it considers the next chunk.
- These macros are generated and very repetitive. Manual edits are high risk: a one-bit shift/mask mismatch can silently corrupt hardware programming.
- Reserved masks are explicitly exported. Misusing them in writes can alter unspecified hardware behavior if consumers do not preserve existing values.
- Similar lane 1 and lane 2 names differ only by lane number and by some surrounding block coverage. Search/replace edits can easily target the wrong lane.
- Mask constants use `L` suffixes and mostly 16-bit values. Consumers that assume narrower signed types or fail to cast appropriately could encounter promotion surprises in generic bit operations.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` starts before this chunk. Lines 2418-2434 contain its register marker, all shift definitions, and first masks; this chunk contains only the remaining masks.
- The lane 1 TX LBERT block immediately preceding the start line belongs to the previous chunk and helps explain the transition into lane 1 RX power-control definitions.
- `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` is only a marker at line 4855 here. Its shift/mask definitions, `STAT_CNT_6`, calibration comparator clock control, additional match controls, and later lane 2 RX/stat/analog blocks continue after this chunk.
- File-level context, including include guards and any generated-file metadata, is outside the requested range and should be resolved by the final per-file merge.


### chunk_be6fd4aec907_0003 lines 4856-7302

# Chunk Research: chunk_be6fd4aec907_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 4856-7302

## Scope

This chunk is a generated-style slice of the AMD DPCS 3.1.4 shift/mask header. It contains preprocessor constants for hardware register bitfields, not executable driver logic. The visible API is a large set of `#define` macros ending in `__SHIFT` or `_MASK`, grouped by register-name comments.

The range contains 2,143 `#define` lines: 1,073 shift macros and 1,070 mask macros. Most fields are 16-bit register fields with masks ending in `L`. The chunk starts inside the `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` register and ends inside the `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` register.

## APIs And Data Defined

The exported interface is the naming convention `DPCSSYS_CR0_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<BLOCK>__<FIELD>_MASK`. Consumers use these constants with AMDGPU register helper macros to pack, mask, extract, or update individual DPCS register fields.

Major visible register families:

- `DPCSSYS_CR0_LANE2_*`: tail of lane 2 digital receive-stat counters, receive statistic match/control fields, MPHY receive controls, analog TX override and equalization controls, analog RX override/calibration/status controls, signal-detect and DCC DAC override fields, followed by lane 2 analog TX/RX register names with sparse bit definitions.
- `DPCSSYS_CR0_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing lane, TX, and RX override/input/output fields for power, clock, reset, data-rate, deemphasis, term-code, DCC, RX detect, and loopback-style handshakes.
- `DPCSSYS_CR0_LANE3_DIG_TX_PWRCTL_*`: lane 3 transmit power-state programming for P0, P0s, P1, and P2, plus TX power-up timing and DCC DAC bank/address/data/ack/range/select fields.
- `DPCSSYS_CR0_LANE3_DIG_TX_CLK_ALIGN_*`, `TX_LBERT_*`, and `RX_STAT_*`: lane 3 TX clock alignment, link BERT controls, receive statistic match/mask/sample/count/stop controls.
- `DPCSSYS_CR0_LANE3_DIG_ANA_*` and `DPCSSYS_CR0_LANE3_ANA_*`: lane 3 analog TX override, termination, equalization, status, DCC DAC override, and analog TX register-name placeholders with selected mask/shift fields.
- `DPCSSYS_CR0_RAWCMN_DIG_*`: common raw DPCS controls for MPLLA/MPLLB override, spread-spectrum override, lane FSM extension, common control, MPLL state, SRAM init, OCLA, supervisor analog override, firmware/PCS IDs, AON RTUNE values for RX/TXDN/TXUP lanes 0-7, SRAM bitline config, power-gating override, supervisor override, VREF statistics, resistance override, ASIC resistance input/output, ref range, and miscellaneous config.
- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS transfer interface fields for TX/RX override inputs, PCS inputs/outputs, adaptation ack/FOM, TX pre/main/post direction, lane number, ATE override, RX EQ delta IQ, TX/RX termination control, RX EQ overrides, and RX phase-2 calibration.
- `DPCSSYS_CR0_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override, status/monitoring, fast RX/TX/SUP state flags, common calibration status, CR lock, TX DCC status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE0_DIG_IRQ_CTL_*`: raw lane 0 interrupt request, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_*`: beginning of raw lane 0 PMA transfer lane override input/output fields for MPLLA/MPLLB lane enables and lane override enable.

## Control Flow

There is no runtime control flow in this range. There are no functions, branches, loops, conditionals, structs, enums, or storage definitions. The only ordering is the generated register-map order:

1. Complete the currently open lane 2 receive-stat counter and continue through lane 2 digital/analog TX/RX controls.
2. Define lane 3 ASIC, TX power-control, TX clock/BERT, RX statistics, and analog TX-related fields.
3. Define raw common DPCS fields for PLLs, common control/state, AON calibration/tuning, power gating, supervisor, VREF, and resistance controls.
4. Define raw lane 0 PCS transfer-interface, FSM, IRQ, and early PMA transfer-interface fields.

Runtime sequencing, polling, delays, and lock ordering are supplied by driver code that includes this header and programs the corresponding registers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly describe mutable hardware state. When used by register access helpers, the fields control or observe:

- Per-lane RX statistic counters, pattern matchers, sample completion flags, and statistic stop/control bits.
- TX analog enable/reset/serial/data-rate controls, term-code overrides, equalization pre/post/main controls, and DCC DAC programming.
- RX analog data-rate, word clock, DFE/adaptation, AFE/CDR/deserializer power, VCO, calibration, DAC, CTLE, slicer, scope, IQ phase, and signal-detect controls/status.
- Lane 3 power-state and power-up timing state for transmit logic.
- Common MPLL and spread-spectrum behavior, common state tracking, SRAM initialization, power-gating overrides, and always-on tuning values.
- Raw lane 0 PCS/FSM/IRQ/PMA handshakes that bridge PCS, PMA, firmware/FSM, and interrupt-control logic.

Reserved-field macros are part of the state contract too: consumers should preserve reserved bits when performing read-modify-write updates unless a hardware specification says otherwise.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` is expected to provide the matching register address macros for the register names whose bitfields are defined here.
- AMDGPU DPCS/DPIO PHY programming code includes generated ASIC register headers and combines offset macros with these `__SHIFT` and `_MASK` macros through register read/write helper macros.
- The file-level include guard and license are outside this chunk but govern the complete header.
- The source of truth for these constants is the AMD hardware register database or silicon documentation used to generate the header; this chunk alone cannot validate that masks match hardware.
- The macro namespace is global after inclusion, so consumers depend on including the DPCS 3.1.4 header that matches the target ASIC generation and not mixing it with incompatible DPCS versions.

## Risks And Invariants

- Boundary risk: line 4856 starts after the comment for `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5`; tools reading only this chunk see the field macros but not the register-comment marker.
- Boundary risk: line 7302 includes only the first mask for `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`; the remaining masks for `LANE_MPLLB_EN_OUT`, `LANE_OVRD_EN`, and `RESERVED_15_3` are after the requested range.
- For each complete field, the `__SHIFT` and `_MASK` values must agree. A mismatch would silently corrupt bit packing or extraction in register helper code.
- Many registers include `*_OVRD_EN` or similar enable fields. Setting value bits without the corresponding override-enable bit may have no hardware effect; setting override-enable with stale value bits can force unexpected PHY behavior.
- Lane 2, lane 3, raw common, and raw lane 0 blocks are adjacent but not interchangeable. Copying a macro from the wrong lane/common namespace would target a similar-looking field in the wrong hardware instance.
- Repeated power-state, RX-stat, interrupt, and tuning registers have highly similar names and masks. Generation or manual edit errors are difficult to detect by inspection because most differences are numeric suffixes or lane prefixes.
- Common raw registers such as MPLL, power gating, supervisor override, VREF, and resistance/tuning fields can affect multiple lanes; incorrect masks may create wider display PHY failures than a single-lane field would.
- Interrupt request, clear, and mask registers use near-identical field names with different side effects in hardware. Consumers must use the matching register macro, not just the matching field bit.
- Reserved masks such as `RESERVED_15_*` should not be interpreted as writable feature bits by consumers.

## Unresolved Cross-Chunk References

- Earlier chunks contain the header guard, address-block comment, and the beginning of DPCS 3.1.4 register definitions.
- The `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` register comment is immediately before this chunk at line 4855.
- The first half of lane 2 register coverage, including earlier ASIC, TX power-control, RX statistic, and analog sections, is before this chunk.
- The rest of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` continues after line 7302, followed by more raw lane 0 PMA/supervisor and later file content.
- Matching offsets, base indices, and any register access tables are outside this shift/mask chunk, most likely in companion generated offset headers and consumer driver code.
- Actual hardware sequencing semantics for PLL, power, calibration, training, and interrupt fields are not encoded in this header; they must be resolved from later research on consumer code or hardware documentation.


### chunk_c81439bde7cc_0004 lines 7303-9723

# Chunk Research: chunk_c81439bde7cc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 7303-9723

## Scope and Role

This chunk is a generated-style AMD DPCS 3.1.4 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` bit positions and matching `_MASK` values for DPCSSYS CR0 raw-lane digital PCS/PMA/FSM/IRQ/TX/RX-control registers.

The range starts in the middle of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`, continues through the remainder of the visible RAWLANE0 PMA/TX/RX-control and ATE override tail, covers a large repeated RAWLANE1 register block, covers the corresponding RAWLANE2 block, and ends inside `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`. It does not implement executable logic; its role is to give AMDGPU DPCS code stable symbolic masks and shifts for composing or decoding MMIO register values.

## Visible API Surface

- The public surface is the macro namespace `DPCSSYS_CR0_RAWLANE{0,1,2}_DIG_*__FIELD__SHIFT` and `DPCSSYS_CR0_RAWLANE{0,1,2}_DIG_*__FIELD_MASK`.
- RAWLANE0 content in this chunk begins with the tail masks for `DIG_PMA_XF_LANE_OVRD_OUT`, then defines PMA supervisor, TX, RX, RTUNE, MPHY, RX-adaptation, TX-control, RX-control, and ATE/PCS override fields through `DIG_PCS_XF_TX_OVRD_IN_2`.
- RAWLANE1 content starts at `DIG_PCS_XF_TX_OVRD_IN` and includes:
  - PCS TX/RX override and PCS input/output registers for pstate, low-power detect, width, rate, MPLL select/enable, TX/RX requests, reset, async/beacon/data enables, loopback controls, RX validity, RX polarity, RX EQ controls, calibration/test enables, termination controls, TX pre/main/post cursor controls, lane numbering, and reserved placeholders.
  - FSM override, status, memory-address monitor, fast RX/TX calibration/adaptation controls, common-calibration status, continuous calibration/adaptation status, flag/status registers, CR lock, TX DCC status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset fields.
  - IRQ status, clear, and mask fields for RX reset/request/rate/pstate/adapt, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, TX reset, and TX request events.
  - PMA interface override/input/output fields for lane MPLL enables, supervisor state, TX/RX request/reset/data/async/beacon/loopback signals, RTUNE request/ack, MPHY PWM/termination/async fields, RX adaptation IQ phase-map override, and TX/RX control status.
- RAWLANE2 repeats the RAWLANE1 PCS, FSM, IRQ, PMA, TX-control, RX-control, and ATE-style field model from `DIG_PCS_XF_TX_OVRD_IN` through `DIG_PCS_XF_ATE_TX_OVRD_IN`.
- The final visible register, `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, is incomplete in this chunk. Only the first shift macros for `DETRX_REQ_OVRD_VAL`, `DETRX_REQ_OVRD_EN`, and `VBOOST_EN_OVRD_VAL` are inside the requested range.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register read/modify/write operations.

The implied usage pattern is:

1. Select a DPCS raw-lane register address from the companion offset header.
2. Use the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants from this file to pack, update, or extract field values.
3. Access the hardware register through AMDGPU register helpers elsewhere in the driver.

Sequencing semantics are only visible by field names and register grouping. PMA request/ack, RTUNE request/ack, IRQ status/clear/mask, FSM calibration flags, TX/RX reset/request controls, and ATE override enable/value pairs imply hardware protocols that must be honored by consumer code outside this chunk.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions in MMIO registers.
- Register fields are mostly 16-bit wide by mask shape, with reserved fields filling unused high bits. Some PCS/FSM status and monitor fields expose multi-bit state-machine or calibration values.
- Override registers generally use paired `*_OVRD_VAL` and `*_OVRD_EN` fields. Consumers must set value and enable bits consistently to avoid unintentionally forcing hardware signals.
- IRQ registers follow status/clear/mask naming patterns. The clear registers expose write-style clear bits by naming convention, while mask registers expose interrupt enable/suppression fields.
- RAWLANE1 and RAWLANE2 are strongly parallel. Most fields have identical shifts and masks with only the lane number changed in the macro prefix, which supports lane-indexed code generation or lane-specific register programming.
- RAWLANE0 is only partially visible in this range, so lane-wide symmetry cannot be fully established from this chunk alone.

## Dependencies and Integration Points

- This header depends on companion DPCS register-offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, for actual MMIO register addresses.
- Driver consumers are expected to combine these masks and shifts with AMDGPU register helper macros/functions that perform field packing, extraction, and read/modify/write operations.
- The macro names encode the ASIC register database contract for DPCS 3.1.4. They must remain aligned with other generated DPCS headers and with any code that selects register names by ASIC version.
- PCS/PMA fields integrate with DisplayPort/PHY lane setup, link training, rate/width/power-state transitions, reset handling, loopback or ATE test paths, receiver adaptation, and transmitter equalization.
- FSM and fast-calibration fields integrate with lane bring-up, RX adaptation/calibration, continuous calibration, common MPLL/RCAL status, and diagnostics.
- IRQ fields integrate with interrupt service and polling paths that observe, mask, and clear lane events.

## Risks and Invariants

- This is generated hardware-definition data. Manual edits are fragile and can be overwritten by regeneration or diverge from the ASIC source database.
- A wrong shift or mask can silently program the wrong hardware bit. The risk is amplified by repeated lane blocks where a copy/generator error may look plausible during review.
- The chunk starts mid-register at `RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`; the matching register comment and early shift/mask fields are in the previous chunk.
- The chunk ends mid-register at `RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; most of that register's shifts and all visible masks continue after the requested range.
- Reserved masks such as `RESERVED_15_*_MASK` are part of the register layout. Consumers should avoid writing reserved bits unless following an established hardware sequence.
- IRQ clear bits and status bits may have write-one-to-clear or edge-sensitive behavior in hardware. Generic read/modify/write code must not accidentally clear pending events or unmask interrupts.
- Override-enable fields can force low-level lane, MPLL, reset, async, beacon, data-enable, termination, and loopback signals. Incorrect use can disrupt active links or calibration.
- Some macro names intentionally contain repeated words, such as field names ending in `_MASK` followed by the generated `_MASK` suffix in other headers. Tooling must preserve generated names exactly.

## Unresolved Cross-Chunk References

- Lines before 7303 contain the beginning of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` and earlier RAWLANE0 PCS/FSM/IRQ context.
- Lines after 9723 contain the remainder of `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including additional shift definitions and masks.
- The companion offset header and any register access helpers are outside this chunk, so this report cannot map fields to numeric register addresses or concrete call sites.
- Whole-file analysis is needed to confirm whether RAWLANE0, RAWLANE1, RAWLANE2, and later lanes are perfectly symmetric across all PCS/PMA/FSM/IRQ groups.
- Hardware sequencing details for calibration, adaptation, power-state transitions, IRQ clearing, ATE overrides, and PMA handshakes are not encoded beyond field names in this chunk.


### chunk_7dc99f2c92a1_0005 lines 9724-12196

# Chunk Research: chunk_7dc99f2c92a1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 9724-12196

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 shift/mask header slice. It contains only preprocessor constants for hardware register bit fields: `__SHIFT` values and matching `_MASK` values grouped under `//DPCSSYS_...` register comments.

The requested range starts in the middle of `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, covers the tail of RAWLANE2 PCS transfer fields, a large complete RAWLANE3 digital/PCS/FSM/IRQ/PMA/TX/RX section, complete RAWAONLANE0 and RAWAONLANE1 always-on lane sections, most of RAWAONLANE2, and ends inside `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`.

The slice has 2,473 lines: 2,112 `#define` lines and 361 register-group comments. It defines no functions, structs, enums, storage objects, include directives, or conditionals.

## APIs And Data Defined

The effective API is a macro namespace consumed by AMD display register helpers. Each field normally appears as:

- `DPCSSYS_...__FIELD__SHIFT`: the least-significant bit position.
- `DPCSSYS_...__FIELD_MASK`: the bit mask for the field.

Major visible register families:

- RAWLANE2 PCS tail: transmit ATE override field tail, master MPLL loop enables, RX ATE override fields, RX override output, and secondary TX override fields.
- RAWLANE3 PCS transfer registers: TX/RX override inputs and outputs, TX/RX PCS input/output state mirrors, adaptation status and figure-of-merit fields, lane number, reserved placeholders, ATE override inputs, RX EQ override, TX/RX termination controls, and RX phase-2 calibration fields.
- RAWLANE3 FSM and interrupt control: FSM override/status/monitor fields, fast RX/TX calibration flags, common-calibration MPLL/RCAL status, lock/OCLA/debug fields, TX DCC flags/status, IRQ status, IRQ clear, and IRQ mask fields for reset, request, rate, pstate, adapt, lane mode, phase-2 calibration, serial loopback, DCC on-demand, and TX reset/request events.
- RAWLANE3 PMA transfer layer: lane/supervisor/MPHY override input/output fields, PMA TX/RX input and output fields, lane rtune control, and RX adapt override output.
- RAWLANE3 TX/RX control: TX FSM and clock control, DCC continuous status, TX/RX OCLA fields, RX FSM control, RX loss-of-signal mask count, RX data-enable override, off-cancel/adapt continuous status, and UPCS OCLA fields.
- RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 always-on lane fields: analog front-end adaptation offsets, DFE reference and data/bypass/error offsets, RX phase adjust, MPLLA/MPLLB coarse tune and disable fields, init power-up status, adaptation controls, fast calibration flags, common calibration status, TX/RX disable overrides, loss-of-signal and signal-detect controls, RX PMA status/overrides, signal-detect calibration codes, VREF generator enable, DCC calibration codes, TX DCC bank/control fields, MPLL bandgap control, signal-detect output overrides, firmware config flags, lane transceiver-mode overrides, RX signal-detect config, and TX DCC config.

Representative field semantics visible from names include reset/request handshakes, power state/rate/width selection, MPLL A/B selection and enable, loopback enables, TX async/data/beacon overrides, RX validity/adaptation/loss-of-signal controls, VCO/ref load overrides, equalization and DFE calibration codes, signal-detect filtering, IRQ status/clear/mask bits, PMA termination and squelch controls, and DCC calibration code storage.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

- Driver code includes this header with the matching DPCS offset header and register accessor macros.
- Consumers select an indexed DPCS register such as `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` from `dpcs_3_1_4_offset.h`, then combine the shift/mask constants in this file to extract or update a field.
- Register helper macros outside this file perform read/modify/write, polling, interrupt acknowledgement, and hardware sequencing.
- The order of groups is generated in hardware address order: RAWLANE2 tail, RAWLANE3 logical register blocks, then RAWAONLANE0/1/2 repeated always-on lane blocks.

The field definitions encode layout only; they do not specify programming order, reset values, valid enumerations, timing constraints, or side effects.

## State And Invariants

The macros are compile-time constants and mutate no state. They describe the bit-level state layout of DPCS indexed hardware registers.

Important invariants visible in the chunk:

- Field pairs must stay consistent: each `__SHIFT` should match the low bit of its corresponding `_MASK`.
- Most fields are 16-bit register fields with masks ending in `L`, commonly using `0x0001L` through `0x8000L` and reserved masks filling unused upper bits.
- RAWLANE3 repeats patterns already visible for RAWLANE2 fields, but with lane-specific macro prefixes and sometimes different field coverage. Renaming or deduplicating by apparent equality would break token-based consumers.
- RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 largely repeat the same always-on lane register layout. The lane number is part of the macro name, while many shifts and masks are identical across lanes.
- IRQ clear groups mirror IRQ status groups, and IRQ mask groups aggregate many of the same event names. These must remain aligned for interrupt code to clear and mask the intended event bits.
- RX/TX override fields frequently use value/enable pairs, such as `*_OVRD_VAL` with `*_OVRD_EN`. Setting only one side has different hardware meaning than setting both.
- Reserved fields are explicitly defined and often cover all unused bits. Consumers should avoid treating reserved masks as writable feature bits.
- DCC calibration code registers use 10-bit code masks such as `0x03FFL` with `RESERVED_15_10_MASK`; this pattern repeats across I/Q, common/differential, and bank 0/1 code registers.

## Dependencies

Direct preprocessor dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` supplies the indexed register addresses, including visible companions such as `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, `ixDPCSSYS_CR0_RAWAONLANE0_DIG_FAST_FLAGS`, and `ixDPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`.
- AMD display register helper macros outside this file depend on exact macro spelling and suffix conventions to concatenate register and field names.
- Adjacent DPCS versions, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain parallel definitions that may be used for cross-version comparison but are not dependencies of this file.

Hardware dependencies inferred from the macro names include DPCS raw lanes, always-on lane calibration logic, PCS/PMA transfer interfaces, MPLL A/B control, RX adaptation and DFE calibration, TX/RX DCC calibration, signal-detect/loss-of-signal logic, and interrupt control for per-lane events.

## Risks

- This header is almost certainly generated from hardware register specifications. Manual edits can compile cleanly while corrupting MMIO bit operations at runtime.
- Chunk-boundary risk is high at both ends: the first visible lines are not the start of their register group, and the final register group continues after line 12196.
- Similar repeated lane blocks make copy/paste mistakes difficult to see. A RAWAONLANE0 constant with a RAWAONLANE1 name, or a RAWLANE3 field copied from RAWLANE2 without checking the offset header, could silently target the wrong lane.
- Shift/mask mismatches are behaviorally serious because common helpers rely on shifting values into the mask. An incorrect shift can leak writes into reserved or unrelated control bits.
- Value/enable override pairs are easy to misuse in consumers. The mask names show many controls where an override value is inert unless the corresponding override enable bit is set.
- IRQ status, clear, and mask fields have similar names but different side effects in hardware. Confusing them in consumers can lose interrupts or leave events stuck asserted.
- Reserved masks are present throughout. Treating them as ordinary writable bits risks undocumented hardware behavior.
- Calibration and adaptation fields affect PHY behavior. Bad values in VCO/ref load, RX EQ, DFE, DCC, signal-detect, or MPLL controls can plausibly destabilize link training or lane bring-up.
- The `_MASK` suffix and `__SHIFT` double-underscore convention are part of a token-concatenation API; even cosmetic renames can break builds or register tables.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1` begins before line 9724. The visible range starts after its first `DETRX_REQ` shift definitions and only includes the rest of that group.
- Earlier RAWLANE2 PCS, PMA, FSM, IRQ, TX/RX, and always-on lane definitions are outside this chunk.
- `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1` continues after line 12196 with its mask definitions, and subsequent RAWAONLANE2 DCC code/config registers are also outside this chunk.
- The matching register offsets are not in this chunk; they must be read from `dpcs_3_1_4_offset.h` to map any field group to an indexed register address.
- Register accessor macros and all runtime users are outside this header, so this chunk alone cannot establish which fields are actually read, written, polled, or left unused.
- Reset values, valid enumerated values, timing requirements, and side-effect rules are not encoded in this header and would require hardware documentation or consumer-code analysis.


### chunk_0706b90b57c9_0006 lines 12197-14655

# Chunk Research: chunk_0706b90b57c9_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 12197-14655

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header segment. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, inline helpers, runtime branches, or mutable storage definitions.

The range starts inside `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`: the register heading and first `RX_DCC_CAL_ICM_CODE__SHIFT` macro are immediately before the requested range, while the reserved shift and masks are inside this chunk. It then covers the tail of RAWAON lane 2, full RAWAON lane 3, full RAWAON lane template `RAWAONLANEX`, support/PLL/analog `SUPX` groups, and the start of `LANEX` digital ASIC/TX groups. The range ends inside `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`, after `TX_P0S_DIG_CLK_EN_MASK`; the remaining masks for that register continue after line 14655.

The visible API surface is 2,133 `#define` directives: 1,068 `__SHIFT` macros and 1,065 `_MASK` macros, grouped under 326 visible register-heading comments. The heading distribution is 16 `RAWAONLANE2`, 82 `RAWAONLANE3`, 82 `RAWAONLANEX`, 112 `SUPX`, and 34 `LANEX` headings.

## APIs And Data Defined

- Each field is exported through generated macro pairs named `DPCSSYS_CR0_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<REGISTER>__<FIELD>_MASK`.
- These macros describe bit positions and masks for DPCS CR0 PHY/control registers. They are field definitions, not register addresses; the paired address/index definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`.
- Most masks are 16-bit `L` literals, such as `0x0001L`, `0x03FFL`, `0xFC00L`, and `0xFFFFL`.
- RAWAON lane 2 content in this range finishes RX DCC calibration code groups and exposes TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware adaptation/calibration config, lane transceiver-mode override/status, and RX signal-detect filter config.
- RAWAON lane 3 and RAWAONLANEX repeat the same broad schema: AFE/DFE offsets, RX adaptation values for IQ/ATT/VGA/CTLE/DFE taps, adaptation done/status, fast flags, slicer controls, common calibration status, adaptation control registers, MPLL disable, TX/RX override outputs, RX signal-detect calibration/codes, VREFGEN/calibration codes, RX DCC calibration codes, TX DCC bank access, signal-detect controls, firmware config, transceiver mode, and RX signal-detect config.
- SUPX groups define support-block fields for ID code placeholders, refclk/div/HDMI clock overrides, MPLLA/MPLLB override and ASIC input fields, SSC peak/stepsize, charge-pump controls, support and prescaler overrides, level controls, bandgap, analog prescaler/RTUNE/BG controls, MPLL power-control override/status/timers/calibration/DAC output, SSC spread type, clock/reset timing, RTUNE config/status/set values, and analog override/status outputs.
- LANEX groups begin a lane-template interface for digital ASIC control: lane override input, TX override inputs/outputs, RX override inputs/equalization/output, lane/TX/RX ASIC inputs and outputs, RX EQ and CDR/VCO ASIC inputs, OCLA, and TX power-control pstate registers `P0` and the start of `P0S`.

## Control Flow

There is no executable control flow in this chunk. The only ordering convention is generated text order: each comment heading groups the following field macros, and shift definitions generally precede mask definitions for the same register.

The typical consuming flow is:

1. DCN 3.1.4 code includes `dpcs_3_1_4_offset.h` and `dpcs_3_1_4_sh_mask.h`.
2. Register helper or table macros paste register and field names into the generated offset, shift, and mask symbols.
3. MMIO or indirect-register helpers use the offset/index macro to find the register and the shift/mask macro pair to isolate, insert, or poll a field.
4. Hardware state changes occur only in consuming code; this header contributes compile-time constants.

The visible field families are involved in lane bring-up, PLL/clock selection, power sequencing, signal detect, RX adaptation/equalization, DCC calibration, firmware-visible config, and debug override flows when used by callers.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers can affect PHY/lane state including RX adaptation values, DFE tap status, slicer controls, VREF and DCC calibration codes, TX DCC bank access, signal-detect filtering/override state, lane transceiver mode, MPLL enable/disable and power-control state, SSC settings, RTUNE calibration, bandgap/reference controls, analog override outputs, TX/RX request/ack signals, rate/width/pstate fields, and TX pstate power gates.
- Many fields are explicit override gates or override values, commonly named with `OVRD`, `OVRD_EN`, `OVRD_OUT`, or `ASIC_IN`. Incorrect writes through consumers can force hardware-managed PHY state away from normal sequencing.
- `RESERVED_*` and placeholder fields are generated as named masks/shifts. They describe occupied bit ranges but should normally be preserved by read-modify-write users unless the hardware contract says otherwise.

## Dependencies

- Direct source consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.
- Address/index definitions are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; this chunk cannot resolve absolute register locations without that partner header and base-address machinery.
- AMD display register access depends on token-pasting helper macros and read/modify/write helpers outside this chunk. Those helpers must apply the generated masks and shifts consistently.
- Related generated DPCS versions in the same directory, such as `dpcs_3_0_3_sh_mask.h`, `dpcs_4_0_0_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, expose homologous field layouts but are not substitutes for the DPCS 3.1.4 contract.
- The authoritative legal values, reset defaults, and sequencing rules come from the ASIC register database or hardware documentation, not from this generated header slice.

## Risks And Invariants

- Exact macro spelling is the API. Token-pasting consumers require stable register names, field names, double-underscore `__SHIFT` suffixes, and `_MASK` suffixes.
- Shift and mask pairs must stay coherent. A wrong shift or mask can compile cleanly while corrupting adjacent hardware fields.
- The chunk boundaries break local completeness checks: the first register is missing its heading and first shift macro, and the final `TX_PSTATE_P0S` register is missing several masks after line 14655.
- RAWAONLANE3 and RAWAONLANEX are highly repetitive; a lane-specific macro accidentally copied into the lane-template namespace, or vice versa, would be hard to detect from C syntax alone.
- MPLLA/MPLLB, TX/RX, and override/input/output groups repeat common field shapes. A generator or manual edit that swaps A/B PLL, value/enable, input/output, or lane/template prefixes can target the wrong hardware behavior while preserving valid-looking names.
- Override-enable fields and analog/PLL calibration fields carry high behavioral risk. Misuse by consumers can disturb link training, PLL lock, signal detect, RX adaptation, power sequencing, or debug/test operation.
- Reserved-bit masks are part of the generated map but are not a license for ordinary writes. Callers should preserve reserved bits unless an external hardware specification requires otherwise.
- Some generated spellings may be fixed quirks rather than typos, for example `SHIFT_MASTER_LANE_ORVD_EN` in the LANEX TX override group. Consumers must use the generated spelling unless all generated headers and users are updated together.

## Unresolved Cross-Chunk References

- Lines before 12197 contain the heading and first shift macro for `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`, plus earlier RAWAON lane 2 calibration groups.
- Lines after 14655 contain the rest of `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`, the subsequent `P1` and later LANEX power/control groups, and the rest of this generated header.
- The matching offset/index macros and any base-address tables are outside this chunk, so field definitions cannot be mapped to absolute MMIO/indirect addresses here.
- The DCN 3.1.4 code paths that decide which fields are actually read, written, or polled are outside this chunk, primarily under AMD display resource/register-access/link/PHY code.
- Legal encodings for multibit fields such as rate, width, pstate, PLL dividers, SSC steps, RTUNE values, VCO/ref load values, adaptation values, DFE taps, CTLE settings, and calibration codes are not defined in this slice.


### chunk_58c76119660f_0007 lines 14656-17095

# Chunk Research: chunk_58c76119660f_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 14656-17095

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 register bitfield header section. It defines preprocessor constants for register field shifts and masks, mostly for 16-bit register fields. There are no C functions, structs, enums, inline helpers, branches, or runtime storage declarations in this range. The exported API surface is the macro namespace itself: `DPCSSYS_CR0_*` lane/register bitfield constants and the beginning of `DPCSSYS_CR1_SUP_*` constants.

The chunk begins in the middle of the `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S` register definition, then covers many complete CR0 lane digital/analog/raw-lane register families, and ends inside the early CR1 SUP register block at `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`.

## API Surface

The API consists of paired macro constants:

- `...__FIELD__SHIFT` gives the bit offset for a field.
- `...__FIELD_MASK` gives the already-shifted bit mask, usually with an `L` suffix.
- Comment-only register headings such as `//DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` group the field macros by hardware register.
- `RESERVED_*` and `NC*` fields document unused or non-connected bits that must normally be preserved when composing register writes.

Major register families visible in this chunk:

- CR0 TX power/control fields: TX P-states P1/P2, residual P0S tail, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT pattern/error injection controls.
- CR0 RX power/calibration fields: RX P-states P0/P0S/P1/P2, RX power-up timing, RX VCO calibration control/timing/status, XAUI comma mask, RX LBERT control/error count, CDR controls/status, DPLL frequency and bounds.
- CR0 RX adaptation/statistics fields: adaptation configuration `ADPT_CFG_0` through `ADPT_CFG_9`, adaptation resets, ATT/VGA/CTLE/DFE status, DFE data/error VDAC offsets, slicer controls, DAC selector registers, CR bank address/data, pattern match controls, statistic/correlation controls and counters.
- CR0 MPHY and analog fields: RX PWM/termination controls, TX analog override outputs, TX termination code and clock override, TX EQ override outputs, RX control/power/VCO/calibration/AFE/scope/slicer/IQ/signal-update controls, analog status, RX termination, MPHY override, signal detect override, and TX DCC DAC override fields.
- CR0 raw lane PCS/PMA/FSM/IRQ fields: PCS transmit/receive override and PCS-facing input/output registers, RX adaptation acknowledgement/FOM/direct TX EQ request registers, lane-number/reserved registers, ATE override registers, TX/RX termination controls, RX phase-2 calibration, FSM override/status/fast-mode flags, IRQ status/clear/mask registers, PMA lane/supervisor/TX/RX/MPHY/adaptation register bridges, and TX/RX control status/override registers.
- CR1 SUP fields at the end: reference-clock override, MPLLA/MPLLB divider clock override, and MPLLA/MPLLB HDMI clock override.

## Control Flow

There is no executable control flow. The implied control model belongs to downstream register access code:

- Callers combine masks and shifts to insert or extract bitfield values from hardware registers.
- Power-state and power-up timing registers encode sequences that hardware FSMs consume for TX and RX power transitions.
- Override registers use paired value/enable fields. A typical caller must program the value field and assert the matching override-enable field to take control away from hardware defaults.
- Status and IRQ registers expose hardware state transitions, while matching `_CLR` registers expose write paths for clearing latched IRQ state.
- CR bank address/data registers imply indirect register access patterns, but the read/write sequencing is not present in this header chunk.

## State Model

The macros name hardware state rather than software state. The chunk exposes these state categories:

- TX P-state state bits: analog reference generator, VCM hold, clocks, reset, serializer, digital clock, data enable, RX detection allowance, VBOOST allowance, and DCC compensation calibration enable.
- RX P-state state bits: AFE enable, clock regulator/clock enable, DESER/CDR enable, VCO frequency/calibration reset, continuous calibration enable, and digital clock enable.
- Calibration and timing state: TX/RX wait intervals, VCO counters, DPLL frequencies, DCC DAC control/range/select/ack, calibration done bits, and fast-calibration flags.
- Adaptation state: CTLE/VGA/ATT/DFE thresholds and step sizes, adaptation starts/resets, adaptation completion flags, slicer levels, and adapted code readbacks.
- Analog override state: many `*_OVRD_VAL` plus `*_OVRD_EN` pairs for TX, RX, AFE, VCO, signal detect, termination, MPHY, DCC, and loopback-oriented settings.
- PCS/PMA bridge state: PCS-side TX/RX request/reset/rate/width/P-state/MPLL/lane mode values and PMA-side TX/RX/supervisor/lane RTUNE values.
- FSM state: jump address/enable/start/override/break controls, monitor state, command-ready and ALU condition bits, lock bits, fast-mode selectors, and common-calibration status.
- IRQ state: RX/TX reset/request/rate/P-state/adapt/phase-cal/lane-mode/loopback/DCC-on-demand IRQ bits, clear bits, and interrupt mask bits.

## Dependencies and Integration

This header depends only on the C preprocessor and the surrounding AMD register-header convention. The actual register addresses are expected to be declared in the corresponding offset/header files or earlier/later sections of this same generated header set. Consumers are likely AMDGPU display or PHY/DPCS bring-up code that uses register accessor macros to read-modify-write the fields defined here.

Important integration expectations:

- These masks must match the register address macros with the same base register names. A shift/mask mismatch can silently write the wrong hardware bit.
- Register access code must know whether each register is direct, indirect, CR-bank-addressed, read-only, write-only, write-one-to-clear, or self-clearing; this chunk only names fields and does not encode access semantics.
- Reserved masks appear throughout. Downstream code should preserve reserved fields during read-modify-write unless hardware documentation explicitly says otherwise.
- Repeated patterns across CR0 raw PCS and ATE registers indicate parallel normal/test paths. Code that supports test/ATE modes must avoid confusing normal PCS override bits with ATE override bits that have similar field names but different bit positions.
- The final CR1 SUP macros indicate a cross-address-block transition from `dpcssys_cr0_*` to `dpcssys_cr1_rdpcstxcrind`; merge-level research must connect this chunk to the following chunk for the rest of CR1 SUP coverage.

## Risks

- The chunk starts after the beginning of `TX_PSTATE_P0S`, so the complete P0S bitfield contract is split across chunks. Any per-register summary built only from this chunk would miss earlier P0S fields.
- The chunk ends mid-CR1 SUP block after `MPLLB_HDMI_CLK_OVRD_IN` begins. The complete CR1 SUP API continues outside this chunk.
- Many fields have nearly identical names with `_OVRD_VAL`, `_OVRD_EN`, `_PCS_IN`, `_PCS_OUT`, `_PMA_IN`, `_OVRD_OUT`, normal, and ATE variants. Manual use is error-prone without strict register-name matching.
- A large number of reserved masks are exposed. Treating these as writable feature bits would risk undefined PHY behavior.
- Some fields imply self-clearing clocks or enables, such as DAC control, AFE update, phase adjust, and termination clock self-clear-disable bits. This header does not say which values are pulses versus persistent state.
- IRQ clear registers are adjacent to IRQ status registers and use similarly named single-bit fields. Confusing status and clear masks can drop interrupts or fail to clear them.
- The CR bank address/data fields are raw 16-bit windows. Higher-level code must provide ordering, locking, and target-bank selection; this chunk does not expose those safety rules.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`; only its final fields are visible here.
- Earlier chunks likely define the register address offsets for these `*_SH_MASK` names or parallel non-mask headers. This chunk alone does not identify hardware addresses.
- Later chunks continue `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN` and likely the rest of CR1 supervisor, PLL, and lane definitions.
- Whole-file synthesis should verify whether every comment-only register heading has address definitions elsewhere, especially headings in this chunk that have no field macros or only reserved/NC fields.


### chunk_d2d3082a15a2_0008 lines 17096-19508

# Chunk Research: chunk_d2d3082a15a2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 17096-19508

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values, plus generated register-name comments. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts at the tail of `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`, immediately after that register's `__SHIFT` definitions from the previous chunk. It then covers a large portion of the CR1 DPCS system and lane register map: supervisor digital/analog PLL, RTUNE, bandgap, lane0 transmit/stat/analog fields, and lane1 transmit/receive override and power-control fields. It ends inside `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, before that register's remaining shifts and all masks.

Visible block transitions are:

- CR1 supervisor PLL clock override tail: `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN` masks only.
- CR1 supervisor MPLL override fields for `MPLLA` and `MPLLB`: enable, divider, VCO, fractional-N, SSC, charge-pump, and gain-scheduled charge-pump controls.
- CR1 supervisor ASIC input and override-output mirror fields for MPLL A/B, div clocks, HDMI clocks, level, bandgap, RTUNE, prescaler, and PMIX state.
- CR1 supervisor analog control and status fields: prescaler, RTUNE, bandgap, switch power measurement, MPLL power-control status/timers/calibration/DAC, SSC generator spread type, clock/reset power-up timing, and RTUNE calibration/configuration/status.
- CR1 lane0 digital ASIC override and ASIC mirror fields, lane0 TX power-state and power-up timing fields, DCC DAC access fields, TX clock-align and LBERT fields, RX statistic/match/counter fields, and lane0 analog TX override/status fields.
- CR1 lane1 digital ASIC override and ASIC mirror fields, including RX override/equalizer/CDR/VCO inputs, OCLA, TX power-state and power-up timing fields, DCC DAC access fields, TX clock-align and LBERT fields, and the start of lane1 RX power-control state fields.

## APIs And Data Defined

- The public API surface in this chunk is 2,170 generated `#define` macros under 243 visible register comment headers.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for bit masks.
- Numeric values are compile-time constants. In this DPCS slice they are mostly 16-bit register field layouts, with masks such as `0x0001L`, `0x001CL`, `0x7F00L`, `0xF800L`, and `0xFFFFL`.
- Macro names are the meaningful exported interface. Consumers can use them directly or through token-pasting register-helper macros that combine register names with field names.

Major visible register families:

- `DPCSSYS_CR1_SUP_DIG_MPLLA_*` and `DPCSSYS_CR1_SUP_DIG_MPLLB_*`: MPLL override controls, multipliers, SSC peak/step-size, fractional-N quotient/remainder/denominator, charge-pump controls, ASIC input mirrors, power-control override/status/timer/calibration fields, analog DAC outputs, and SSC generator spread type.
- `DPCSSYS_CR1_SUP_DIG_SUP_*`, `PRESCALER_*`, `LVL_*`, `BANDGAP_*`, and `RTUNE_*`: supervisor-level override controls, output mirrors, analog tuning requests, bandgap/prescaler/level inputs, RTUNE set values/status/config counters, and TX calibration code.
- `DPCSSYS_CR1_SUP_ANA_*`: direct supervisor analog control fields for prescaler, RTUNE, bandgap, and switch power measurement.
- `DPCSSYS_CR1_LANE0_DIG_ASIC_*`: lane0 digital override inputs/outputs and ASIC mirror fields for TX and RX-facing lane signals.
- `DPCSSYS_CR1_LANE0_DIG_TX_PWRCTL_*`: lane0 TX P-state templates for P0, P0S, P1, and P2, TX power-up timing, DCC CR-bank/DAC access controls, clock alignment, and LBERT controls.
- `DPCSSYS_CR1_LANE0_DIG_RX_STAT_*`: lane0 RX statistic data masks, match controls, statistic controls, sample counts, statistic counters, calibration clock control, and stop control.
- `DPCSSYS_CR1_LANE0_DIG_ANA_*` and `DPCSSYS_CR1_LANE0_ANA_*`: lane0 analog TX override outputs, termination/equalization/DCC/status fields, direct analog override measurement/power/alt-bus/ATB/DCC/term/misc fields.
- `DPCSSYS_CR1_LANE1_DIG_ASIC_*`: lane1 lane/TX/RX override inputs, RX equalizer override inputs, override outputs, ASIC mirror inputs/outputs, RX CDR/VCO inputs, and OCLA.
- `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_*`: lane1 TX P-state templates for P0, P0S, P1, and P2, TX power-up timing, DCC CR-bank/DAC access controls, clock alignment, and LBERT controls.
- `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_*`: lane1 RX power-state templates for P0, P0S, P1, and the beginning of P2.

## Control Flow

There is no direct runtime control flow in this chunk. The preprocessor only publishes symbolic bit layouts.

The typical consuming flow is:

1. A DCN 3.1.4 implementation source includes this header together with the matching DPCS offset header.
2. Register definitions or register-helper macros refer to the exported field names, either directly or through token-pasted identifiers.
3. AMD display register helpers use each `__SHIFT` and `_MASK` pair to pack, update, read, or decode a field in a hardware register.
4. The resulting MMIO transactions program CR1 DPCS supervisor PLL/tuning state and per-lane PHY TX/RX override, calibration, power, diagnostic, and status behavior.

Because this file only supplies field layout data, a wrong constant does not create local control-flow symptoms. It instead changes how downstream driver paths manipulate hardware bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate hardware state in CR1 DPCS supervisor and lane registers.
- Visible supervisor state includes MPLL enable/divider/VCO/fractional-N/SSC settings, charge-pump parameters, PMIX state, prescaler/bandgap/RTUNE state, calibration status, clock/reset power-up timing, and analog override outputs.
- Visible lane0 state includes TX override inputs/outputs, TX equalization and termination override outputs, TX power-state templates, TX power-up timing, DCC DAC addressing/control/acknowledge fields, LBERT fields, and RX statistic/match/counter controls.
- Visible lane1 state includes TX/RX override inputs, RX equalizer/CDR/VCO ASIC inputs, TX power-state templates, TX power-up timing, DCC DAC controls, LBERT fields, and RX power-state templates.
- Many fields are paired enable/value controls, for example `*_OVRD_EN`, `*_OVR_EN`, `*_UPD`, request/acknowledge pairs, force/disable/status-style fields, and explicit reserved bit ranges. Those pairings are important state invariants for callers that update one field while preserving neighbors.

## Dependencies

- This header is protected by the file-level `_dpcs_3_1_4_SH_MASK_HEADER` include guard opened near the top of the file and closed after later chunks.
- The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. This chunk supplies bit layouts; the offset header supplies register addresses such as `ixDPCSSYS_CR1_SUP_DIG_MPLLA_OVRD_IN_0` and lane1 TX power-control offsets.
- A visible in-tree include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h` alongside the DCN 3.1.4 offset/mask headers before including `reg_helper.h`.
- Field macros are normally consumed by AMD display register helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, and `REG_GET`, or by generated register-list macros in DCN resource and hardware programming code.
- Hardware semantics depend on the ASIC register database that generated this header. That source database is not present in this chunk.

## Risks And Invariants

- Generated-map fidelity is the core invariant. Manual edits to shifts, masks, field spelling, or register spelling can compile cleanly while redirecting MMIO updates to the wrong bit range.
- Shift/mask pairs must stay consistent. For example, a shift of `0x7` with a multi-bit mask starting at bit 7 must remain aligned; otherwise helper macros will silently pack values incorrectly.
- The chunk contains many repeated A/B and lane0/lane1 families. Copying a field between `MPLLA` and `MPLLB`, or between lane0 and lane1, can produce plausible names that target the wrong physical block.
- P-state definitions for TX and RX are dense and adjacent. Wrong masks in `TX_PSTATE_*` or `RX_PSTATE_*` fields can enable analog blocks in the wrong order, leave reset asserted, skip clock enables, or alter RX detection/VBOOST permissions.
- Calibration and tuning fields are hardware-sensitive: RTUNE, charge-pump, VCO calibration, DCC DAC, termination code, and equalization masks can affect link stability rather than failing at compile time.
- Reserved fields are explicitly represented. Consumers should preserve reserved bits unless the hardware sequence intentionally writes a documented full-register value.
- Debug/statistic fields such as LBERT, RX stat match/control/counters, OCLA, ATB, and DCC bank access can expose diagnostic behavior. Mispacked fields may make diagnostics unreliable or acknowledge the wrong request/status bit.
- This line range begins and ends mid-register. Local completeness checks must not assume the first and last visible register families are complete within this chunk.

## Unresolved Cross-Chunk References

- Lines before 17096 contain the start of the file, license/include guard, the CR0 DPCS map, earlier CR1 definitions, and the `__SHIFT` definitions for `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`; this chunk only includes that register's masks.
- Lines after 19508 contain the rest of `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, including remaining shifts and masks, plus later lane1 RX power-up timing/VCO calibration fields and subsequent DPCS register families through the final `#endif`.
- The matching offset macros are outside this chunk, so absolute MMIO addresses and base-instance mapping cannot be derived from this slice alone.
- The C call paths that use these field macros are outside the chunk. Field-level intent is inferred from generated names, comments, and include relationships, not from direct driver behavior in this slice.
- The authoritative generated-register source is not visible, so this report cannot validate whether repeated masks, reserved gaps, or field widths are hardware-intentional beyond local naming consistency.


### chunk_8840763697a5_0009 lines 19509-21935

# Chunk Research: chunk_8840763697a5_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 19509-21935

## Scope

This chunk is part of a generated AMD DPCS 3.1.4 register shift/mask header. It contains only C preprocessor definitions for packed hardware register fields and register-field comment markers; there are no functions, structs, storage definitions, executable statements, loops, or branches.

The range starts inside `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, after that register's shift definitions and at its mask definitions. It then covers the rest of lane 1 receive power, VCO, CDR, adaptation, statistics, MPHY, and analog TX/RX override/status macros, enters lane 2 digital ASIC override/status macros, lane 2 TX power/control macros, lane 2 RX power/VCO/CDR/adaptation/statistics macros, and ends inside the shift definitions for `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT`.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants are predominantly 16-bit register field descriptions with `0x....L` masks. They are intended to be paired with register offsets from `dpcs_3_1_4_offset.h` and with driver-side read/modify/write helpers such as `REG_SET_FIELD`-style macros.

Visible lane 1 API groups include:

- RX power control and timing: tail masks for `RX_PSTATE_P2`, `RX_PWRUP_TIME_1`, `RX_PWRUP_TIME_2`, and `RX_PWRUP_TIME_3`.
- RX VCO calibration and status: `RX_VCO_CAL_CTRL_0..2`, `RX_VCO_CAL_TIME_0..1`, and `RX_VCO_STAT_0..2`.
- RX alignment, LBERT, CDR, and DPLL: XAUI comma mask, LBERT control/error count, CDR control/status, DPLL frequency, and DPLL frequency bounds.
- RX adaptation: `ADPT_CFG_0..9`, reset controls, ATT/VGA/CTLE/DFE status, slicer offsets/levels, DAC control selection, and adaptation CR bank address/data.
- RX statistics: load value, data mask, match controls, stat controls, sample counters, statistic counters 0-6, calibration comparison clock control, and stat stop.
- MPHY and analog controls: MPHY PWM/termination/stable-count fields; digital analog TX overrides, TX termination/equalization/DCC fields, RX control/power/VCO/calibration/AFE/scope/slicer/sigdet fields, analog status fields, and a group of lane-1 analog reserved/NC fields.

Visible lane 2 API groups include:

- ASIC lane/TX/RX override inputs and outputs, including request, power state, rate, width, PLL selection, data enable, EQ cursor/pre/post controls, CDR/alignment/SSC controls, ACJTAG/loopback, and acknowledgment/status fields.
- ASIC non-override input/output views for lane, TX, RX, RX EQ, and RX CDR/VCO state.
- TX power control: TX P-state P0/P0S/P1/P2 masks, TX power-up timing, DCC CR-bank and DAC control fields, TX clock alignment, and TX LBERT control.
- RX power/VCO/CDR/adaptation/statistics blocks that mirror the lane-1 RX families for lane 2.
- The beginning of lane-2 analog TX override output fields, with shifts through `TX_ANA_CLK_EN` visible in this chunk and the rest outside the range.

## Control Flow

There is no software control flow in this chunk. Inclusion expands compile-time constants only.

The implied hardware programming flow is visible from the field families:

1. Driver code selects a DPCS lane/register address from the companion offset header.
2. It composes or extracts bitfields with the matching `__SHIFT` and `_MASK` constants.
3. It writes lane TX/RX request, rate, width, power-state, PLL, calibration, or override fields, often through read/modify/write sequences.
4. It polls or samples corresponding status/acknowledgment fields such as TX/RX ACKs, VCO calibration done/status, DPLL/CDR status, adaptation status, stat counters, and analog status outputs.

Lane 1 is mostly in RX and analog override/status phases in this range, while lane 2 restarts from lane-level ASIC override inputs, proceeds through TX power sequencing, and then reaches RX configuration/status blocks.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. Their practical state model is the hardware state encoded by the targeted DPCS registers.

When consumed by driver code, this chunk describes state such as:

- RX analog power enables for AFE, clock regulators, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable across P-states.
- Power-up timing and fast-start/skip controls for RX and TX sequencing.
- VCO calibration control values, timing windows, FSM state, calibration done, counter values, VCO direction/correctness, and frequency-tune values.
- CDR and DPLL tuning state, SSC on/off counters, phase update gain, lock/phase detect status, and DPLL frequency bounds.
- Adaptive equalization controls and status for attenuation, VGA, CTLE, DFE taps, slicer levels, DAC control selection, and reset/update behavior.
- Statistics and pattern-match state, including programmable masks/patterns, source selections, sample counters, statistic counters, pause/clock/valid-loss controls, and stop controls.
- Digital-to-analog override outputs for TX/RX analog enable, data rate, PLL clocks, reset, serial enable, termination, equalization, DCC calibration, RX scope/slicer, IQ/phase adjustment, signal detection, and analog status readback.
- Lane-2 ASIC override and non-override handshake state for TX/RX requests, P-states, rates, widths, cursor/pre/post settings, CDR/alignment controls, loopback, ACJTAG, and ACK/result readbacks.

Many fields share the same 16-bit register with reserved fields. Callers must preserve unrelated and reserved bits unless the hardware specification explicitly requires writing them.

## Dependencies

This file is protected by the `_dpcs_3_1_4_SH_MASK_HEADER` include guard and has an MIT SPDX/license header. It has no C includes in the visible prologue.

The functional companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, which provides the register offsets/indexes that these field macros describe. Other DPCS generations in the same directory provide similar generated headers, but this chunk's constants are specific to DPCS 3.1.4 naming and layout.

Runtime consumers depend on AMDGPU register helper infrastructure and on the DPCS/display PHY programming code that knows access width, address spaces, lane selection, read/write permissions, ordering, delays, and polling rules. Those semantics are not encoded in this mask header.

## Risks And Invariants

- Boundary incompleteness: line 19509 begins after the `RX_PSTATE_P2` shift definitions, and line 21935 ends before the lane-2 `ANA_TX_OVRD_OUT` mask definitions and later fields.
- Generated-header fragility: a one-bit shift or mask error can silently misprogram PHY hardware while still compiling cleanly.
- Shift/mask pairing is mandatory. Similar lane-1 and lane-2 names make accidental cross-lane macro use easy.
- Repeated lane patterns are intentional. Lane 2 RX blocks mirror lane 1 RX blocks, and TX P-state blocks repeat across P0/P0S/P1/P2 with small differences such as `ALLOW_VBOOST` in P2.
- Reserved and `NC` fields are exposed as masks. They should not be treated as ordinary writable configuration without hardware documentation.
- Several fields imply hardware handshakes or self-clearing clocks, such as DAC requests/ACKs, calibration clocks, term-code clocks, and reset/update controls. The macros do not encode required wait loops or clear semantics.
- Many masks use `L`-suffixed integer constants. Consumers should keep the intended register width and signedness in mind when combining masks in wider C expressions.
- Status and control fields can share similar names across `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, and `ASIC_OUT` groups; the direction of the signal must be inferred from the register name and hardware spec, not from the macro suffix alone.

## Unresolved Cross-Chunk References

- Previous chunk needed for the full `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2` register, including all shift definitions and preceding lane-1 P-state context.
- Previous chunks needed for earlier lane-1 ASIC/TX/RX setup and the file-level address block ordering before this range.
- Subsequent chunk needed for the remainder of `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT`, including masks and later lane-2 analog TX/RX override/status definitions.
- `dpcs_3_1_4_offset.h` is required to map these field names to concrete register offsets/index values.
- Driver code outside this source range is required to determine which fields are read-only, write-only, write-one-to-clear, self-clearing, polling-driven, power-domain gated, or subject to sequencing delays.


### chunk_09de8ae5318b_0010 lines 21936-24378

# Chunk Research: chunk_09de8ae5318b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 21936-24378

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 shift/mask header slice. It contains preprocessor constants only: no functions, types, storage, inline helpers, or executable logic. The macros encode bit positions and masks for DPCSSYS CR1 lane/common/raw-lane hardware register fields, intended to be paired with register offset definitions from the companion DPCS 3.1.4 offset header.

The chunk starts inside `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT` and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT`, so both boundary register blocks are incomplete in this slice.

## API Surface

The exported API is 2,146 `#define` constants following the generated AMD register naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major visible macro groups:

- Tail of `DPCSSYS_CR1_LANE2_DIG_ANA_*` and `DPCSSYS_CR1_LANE2_ANA_*`: lane 2 analog TX/RX override, termination, EQ, calibration, status, MPHY, signal detect, DCC DAC, and reserved analog register field layouts.
- `DPCSSYS_CR1_LANE3_DIG_ASIC_*`: lane 3 ASIC-side lane/TX/RX override inputs and outputs, request/ack status, pstate/rate/width/MPLL selection, cursor/pre/post controls, reset, async, loopback, and repeated master-lane/digital-clock override fields.
- `DPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-state layouts for P0, P0S, P1, and P2, plus power-up timing, DCC CR bank, DAC control/range/select/ack/address, clock alignment, LBERT, and RX statistic/counter/match/control fields.
- `DPCSSYS_CR1_LANE3_DIG_ANA_*` and `DPCSSYS_CR1_LANE3_ANA_*`: lane 3 analog TX override, termination, EQ, status, DCC DAC override, fast-start/loopback/ACJTAG fields, and reserved analog TX registers.
- `DPCSSYS_CR1_RAWCMN_DIG_*`: common raw digital control for PHY reset, MPLLA/MPLLB override and bandwidth/SSC controls, lane FSM extension, common control, MPLL state, OCLA, supervisor analog override, firmware/PCS IDs, RTUNE values, SRAM built-in logic, power-gate override, supervisor override, VREF status, reset handshake, and miscellaneous common timing.
- `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS transfer interface TX/RX override and PCS input/output fields, adaptation acknowledgements/FOM, TX pre/main/post direction, lane numbering, ATE override, RX EQ override, termination control, and RX phase-2 calibration fields.
- `DPCSSYS_CR1_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override/status/monitor fields, fast RX startup/adaptation/calibration path controls, common calibration status, continuous calibration/adaptation flags, lock/status, TX DCC flags/status, OCLA, TX EQ update, RCAL status, and IQ phase offset.
- `DPCSSYS_CR1_RAWLANE0_DIG_IRQ_CTL_*`: raw lane 0 interrupt status, clear, and mask definitions for RX/TX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, loopback, and DCC on-demand events.
- Start of `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_*`: PMA transfer interface lane/supervisor/TX/RX override and PMA input acknowledgement fields.

Most masks are 16-bit hexadecimal values with an `L` suffix. This header supplies layout constants only; it does not describe legal enum values, access direction, sequencing, or MMIO addresses by itself.

## Control Flow

There is no runtime control flow in this chunk. The order is declarative and follows hardware register organization:

1. Complete part of lane 2 analog TX/RX and MPHY-related register field definitions.
2. Define lane 3 ASIC-facing override/status fields.
3. Define lane 3 TX power-control, timing, DCC, clock-alignment, LBERT, RX-stat, and analog TX field layouts.
4. Move into common raw digital CR1 definitions for PLLs, SSC, calibration, RTUNE, reset, power gating, and supervisor state.
5. Enter raw lane 0 PCS transfer-interface definitions for TX/RX request, reset, rate, width, adaptation, EQ, and loopback handshakes.
6. Define raw lane 0 FSM status/fast-path and IRQ status/clear/mask fields.
7. Begin raw lane 0 PMA transfer-interface fields, ending mid-register.

Any behavioral sequencing is implemented by downstream driver code that combines these masks and shifts with MMIO reads/writes.

## State And Data Model

The chunk models static hardware register bit layouts:

- `__SHIFT` constants encode the low bit of each register field.
- `_MASK` constants encode the field width and bit placement.
- Fields named `*_OVRD_VAL`, `*_OVRD_EN`, `*_OVRD_IN`, and `*_OVRD_OUT` expose override datapaths where one bit or field carries a forced value and a neighboring bit enables the override.
- Fields named `REQ`, `ACK`, `RESET`, `PSTATE`, `RATE`, `WIDTH`, `MPLL*`, `DATA_EN`, and `LPD` describe TX/RX power, link-state, and clock/PLL handshakes.
- Status-style fields such as `*_ACK`, `*_RESULT`, `*_VALID`, `*_STATUS`, `*_DONE`, `*_IRQ`, and `*_IRQ_CLR` are represented with the same macro form as control fields; the header does not encode read-only, write-one-to-clear, or side-effect semantics.
- Repeated lane and state patterns are represented by distinct macro names, not arrays. Lane 2 and lane 3 analog blocks share similar field layouts; raw lane 0 PCS/FSM/IRQ/PMA transfer blocks form a separate namespace.
- Many fields are split across registers by hardware naming, such as timing high/low parts, DCC bank address/data/select/ack, and fast RX calibration/adaptation sub-states.

There is no mutable C state in this file. State changes happen only when other code applies these constants to DPCS MMIO registers.

## Dependencies

Direct dependencies inside this chunk are only C preprocessor syntax and the generated register naming scheme. The file has no includes, function calls, type references, or macro invocations.

Repository-visible companion definitions:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` defines the matching `ix...` register offsets for registers in this chunk, for example `ixDPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.
- Other DPCS/DCN generation headers contain similar or copied field names for nearby IP versions, so callers must keep the 3.1.4 offset and 3.1.4 shift/mask headers paired.
- Downstream AMDGPU display and PHY programming code is expected to consume these constants through generated register-access helpers or register table initializers; those helpers are outside this chunk.

## Risks

- Incorrect masks or shifts can silently corrupt DPCS MMIO programming, affecting PHY reset, PLL selection, TX/RX power sequencing, lane rate/width, equalization, termination, calibration, loopback, interrupt handling, and power-gate handshakes.
- Override fields are especially sensitive: setting an override enable bit with an unintended value can force a lane or common block away from hardware/firmware-controlled behavior.
- Status, clear, and mask registers have different access semantics, but the macro names alone do not enforce read-only or write-one-to-clear behavior. Misuse depends on downstream call sites.
- Repeated lane/common/raw-lane patterns are vulnerable to generator drift or manual copy mistakes because field names differ mainly by lane number, direction, or `_IN`/`_OUT` suffix.
- Boundary slicing makes this report incomplete for two registers: the lane 2 TX override register begins before this chunk, and the raw lane 0 PMA RX override register continues after it.
- Cross-generation headers define many identical-looking DPCSSYS symbols. Mixing `dpcs_3_1_4_offset.h` with another generation's sh/mask header, or vice versa, would be difficult to diagnose from compile-time behavior alone.

## Unresolved Cross-Chunk References

- Lines 21930-21935 contain the beginning of `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT`, including earlier shift definitions for `TX_ANA_CLK_SHIFT`, `TX_ANA_DATA_EN`, `TX_ANA_REFGEN_EN`, `TX_ANA_VCM_HOLD`, and `TX_ANA_CLK_EN`. Full coverage of that register depends on the previous chunk.
- Lines after 24378 complete `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` with the remaining masks for RX reset, loopback, RX PMA data enable, and reserved bits, then continue into further raw lane 0 PMA transfer registers. Full coverage depends on the next chunk.
- Register offsets, base addresses, and instance mapping are outside this header slice and must be resolved from `dpcs_3_1_4_offset.h` or higher-level generated register tables.
- Enumerated values for fields such as `PSTATE`, `RATE`, `WIDTH`, MPLL dividers, SSC controls, EQ controls, calibration modes, and IRQ mask polarity are not defined here and require driver logic or hardware documentation.


### chunk_51ef48120d3c_0011 lines 24379-26798

# Chunk Research: chunk_51ef48120d3c_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 24379-26798

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header segment. It contains only C preprocessor constants for hardware register bitfields: `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, storage definitions, branches, loops, or executable statements.

The range starts mid-register in `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT`, after that register's shift definitions and first two masks. It then continues through the remainder of RAWLANE0 PMA/TX/RX/PCS ATE groups, the full visible RAWLANE1 block, and most of the RAWLANE2 block through `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3`. The range ends before the final `RESERVED_15_8_MASK` for that RAWLANE2 register.

The chunk has 2,146 `#define` lines and 274 register-group comment delimiters. The visible register groups are mostly 16-bit field layouts, with many high bits named as `RESERVED_*`.

## APIs And Data Defined

The exported API surface is the macro namespace consumed by AMDGPU DPCS register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask in the hardware register.
- Register-group comments identify the packed register to which the following field constants belong.

Major visible families include:

- RAWLANE0 tail definitions for PMA receive override/status, lane retune request/ack, MPHY override, TX/RX control, PCS ATE RX/TX overrides, master MPLL loop control, VCO/ref load override, RX valid override, and TX-to-RX loopback override.
- RAWLANE1 complete groups from PCS TX/RX override and PCS input/output fields through lane numbering, reserved registers, ATE overrides, RX equalization, TX/RX termination control, RX phase-2 calibration, FSM control/status/fast-calibration flags, IRQ status/clear/mask registers, PMA override/status groups, TX/RX control, and PCS ATE groups.
- RAWLANE2 corresponding groups from PCS TX/RX through lane/FSM/IRQ/PMA/TX/RX/ATE fields, ending in `ATE_RX_OVRD_IN_3`.

The fields describe DPCS lane state and controls such as reset/request handshakes, power state (`PSTATE`), low-power disable (`LPD`), link width/rate, MPLL A/B select and enable, master MPLL override/loop state, TX async/beacon controls, RX/TX loopback enables, RX LOS and valid status, RX/TX data enable, PMA PWM/async/termination controls, RX equalization override values, calibration flags, FSM jump/break/lock/status bits, DCC status, IRQ status/clear/masks, and analog calibration load override fields.

## Control Flow

There is no software control flow inside this chunk. All control flow is indirect through consumers that include this header and use the macros to read, compose, update, or decode hardware register fields.

The implied consuming flow is:

1. Include `dpcs_3_1_4_offset.h` for register indices such as `ixDPCSSYS_CR1_RAWLANE*_DIG_*`.
2. Include this `dpcs_3_1_4_sh_mask.h` file for field positions and masks.
3. Use register helper macros, normally by token-pasting a register and field name, to combine an offset/index with the matching `__SHIFT` and `_MASK`.
4. Perform an indexed DPCS register read/write or read-modify-write through AMD display register access helpers.

Hardware sequencing is not encoded here, but the fields imply sequencing in consumers: reset/request/ack handshakes, enabling/disabling TX/RX data paths, changing rate/width/P-state/MPLL selections, polling calibration done/status flags, clearing IRQ bits, and masking or unmasking lane events.

## State And Data Effects

The macros themselves create no runtime state and have no direct side effects. They are compile-time constants.

When used by driver code, the fields represent or affect DPCS CR1 RAWLANE hardware state:

- PCS TX/RX control state: reset, request, acknowledgment, rate, width, low-power state, P-state, MPLL selection, async enable, beacon enable, detect-RX request/result, and loopback.
- PMA-facing state: TX/RX PMA request/ack, data enable, PWM clocks/data, async enable, termination control, lane retune request/ack, VCO/ref load override values, and RX IQ phase map.
- RX signal and adaptation state: LOS LFPS enable/threshold, RX valid, adapt request/continue/offcan continue, RX equalization, DFE/AFE adaptation, IQ phase offset, and phase-2 calibration request/ack.
- FSM and calibration state: FSM override/jump/break control, memory address/status monitor values, fast RX/TX calibration flags, common calibration status, DCC flags/status, CR lock bits, and OCLA observation enables.
- Interrupt state: per-lane IRQ status, clear, and mask fields for reset, request, rate, P-state, adaptation, lane mode, phase-2 calibration, loopback, DCC on-demand, and TX reset/request events.

Many registers contain paired value and enable fields, for example `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must usually set the value field and the corresponding enable bit together to make an override effective.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs/dpcs_3_1_4_offset.h` and this `dpcs/dpcs_3_1_4_sh_mask.h` header for DCN 3.1.4 resource setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; it maps these register names to `ixDPCSSYS_CR1_RAWLANE*_*` register indices.
- Runtime access depends on AMD display register helper macros and tables that pair register offsets with shift/mask fields, such as `REG_GET`, `REG_UPDATE`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related DC resource/link-encoder patterns.
- The authoritative valid values, reset values, read/write permissions, and sequencing rules are not in this generated mask header. They must come from the ASIC register database/specification and from the DCN 3.1.4 code paths that program DPCS.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A wrong bit position or mask can compile cleanly while programming the wrong hardware bit.
- Shift/mask pairing is mandatory. Each field's `__SHIFT` must be used with the same register and field's `_MASK`; repeated lane blocks make copy/paste or token-paste mistakes easy to miss.
- The range is boundary-incomplete. It starts after some `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` shifts and masks, and it ends before `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3__RESERVED_15_8_MASK`.
- RAWLANE0, RAWLANE1, and RAWLANE2 use highly similar layouts, but they are not interchangeable API names. Instance number errors can compile if another lane macro exists, yet target a different physical lane.
- Reserved masks are part of the generated layout and should not be treated as usable feature bits. Read-modify-write callers must preserve unrelated and reserved fields unless the hardware spec says otherwise.
- Several fields represent status, clear, lock, calibration, or IRQ mask semantics. This header does not indicate whether a field is read-only, write-one-to-clear, sticky, self-clearing, power-gated, or timing-sensitive.
- Narrow 16-bit masks are written as C integer constants with an `L` suffix. Consumers should avoid signedness or width assumptions when combining them in wider expressions.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` field definition, including its group comment and the missing shift definitions.
- The next chunk is needed for the final reserved mask of `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and the following RAWLANE2 groups.
- `dpcs_3_1_4_offset.h` is required to map each visible field group to the corresponding indexed register address.
- Driver consumers outside this chunk are required to determine actual access paths, lane-selection rules, polling/clear sequencing, and which fields are used for DCN 3.1.4 link training, calibration, and interrupt handling.
- The hardware register source database/specification is outside the repository chunk, so reset values, legal enumerations for multi-bit fields, and reserved-bit handling cannot be fully verified here.


### chunk_1af340cb244a_0012 lines 26799-29278

# Chunk Research: chunk_1af340cb244a_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 26799-29278

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 register shift/mask header segment. It is data-only C preprocessor content: no functions, types, storage, include directives, branches, loops, or executable statements are present.

The requested span contains 2,108 visible `#define` constants, split into 1,055 `__SHIFT` macros and 1,053 `_MASK` macros, plus 372 visible register-comment blocks. The slight shift/mask mismatch is caused by chunk boundaries: the first line is the final mask from `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3`, and the last line ends inside the shift definitions for `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.

Major visible families:

- Tail of CR1 raw lane 2 PCS transfer override fields.
- Full CR1 raw lane 3 PCS, FSM, IRQ, PMA transfer, TX/RX control, and ATE override field groups.
- Repeated CR1 raw always-on lane 0, lane 1, and most of lane 2 adaptation/calibration/status/override groups.

## APIs And Data Defined

The exported API is the generated macro namespace consumed by AMDGPU register helper code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

For CR1 raw lane 3, visible register groups include:

- PCS transfer input/output controls for TX/RX: `TX_OVRD_IN`, `TX_OVRD_IN_1`, `TX_PCS_IN`, `TX_OVRD_OUT`, `RX_OVRD_IN`, `RX_OVRD_IN_1`, `RX_PCS_IN*`, `RX_OVRD_OUT*`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, lane number, reserved scratch fields, ATE override inputs, RX equalization overrides, TX/RX termination controls, and RX phase-2 calibration.
- FSM controls and status: override control, memory address/status monitors, fast RX startup/adaptation/calibration step enables, continuous calibration/adaptation flags, `FAST_FLAGS`, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration MPLL/RCAL status, and RX IQ phase offset.
- IRQ fields: individual RX reset/request/rate/pstate/adaptation/phase-calibration/lane-loopback/DCC/TX request interrupt status and clear bits, plus `IRQ_MASK` and `IRQ_MASK_2`.
- PMA transfer controls: lane/supervisor/TX/RX PMA override and PMA-in fields, RTUNE control, MPHY override fields, and RX adaptation override output.
- TX/RX control fields: TX FSM/clock/DCC/OCLA status and RX FSM/LOS/data-enable/off-cancel/adapt-continuation/OCLA status.
- PCS ATE override groups for TX/RX, master MPLL loop, RX valid override output, and TX data/async loopback override input.

For CR1 raw always-on lane 0-2, visible repeated groups include:

- Analog/adaptation observation fields such as AFE attenuation/CTLE offsets, RX adaptation IQ/FOM, DFE summer/phase/ref-level/data/bypass/error offsets, RX IQ phase adjust, MPLLA/MPLLB coarse tune, power-up done, RX ADPT ATT/VGA/CTLE/DFE tap status, RX adapt done, slicer control, common-calibration MPLL/RCAL status, and fast flags.
- Adaptation control placeholders `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, TX/RX override input, RX LOS mask control, RX signal-detect filter control, RX signal statistics, PMA squelch/VREF/termination/signal-detect overrides, signal-detect calibration and code fields, calibration code placeholders, RX DCC calibration codes, TX DCC bank address/data/control, MPLL background control, firmware adaptation/calibration config, lane transceiver mode override/input, and RX signal-detect config.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is indirect: driver code includes this header, combines these constants with matching register-offset macros, then uses register helper macros or raw read/write helpers to program hardware fields.

The implied consuming flow is:

1. Select a DPCS 3.1.4 CR1 register index from the companion offset header.
2. Use a matching `__SHIFT`/`_MASK` pair from this header to encode a field value or extract a field from a register value.
3. Perform an MMIO or indexed-register read/modify/write through AMDGPU display/DPCS access helpers.
4. Hardware applies or reports lane PCS/PMA/FSM/IRQ/adaptation/calibration state.

Because these are token-pasted C macros, the register and field names are compile-time API. A spelling or prefix mismatch can break compilation, while a numeric mask/shift mismatch can compile cleanly and change hardware behavior.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with hardware bit-layout constants.

When consumed by driver code, the fields represent or control hardware state such as:

- TX/RX reset, request, pstate, low-power detect, width, rate, MPLL selection/enable/state, async enable, beacon enable, loopback, data enable, and valid/ack handshakes.
- RX adaptation request/continuous/off-cancel controls, loss-of-signal thresholds, VCO/reference lock override values, phase-2 calibration requests, equalization deltas, TX pre/main/post cursor direction values, and adaptation figure of merit.
- FSM fast-path and continuous calibration flags for RX startup, AFE/DFE/bypass/ref-level/IQ calibration, RX/TX power and VCO steps, supervisor steps, common calibration status, CR lock, TX DCC status, and OCLA observation.
- Interrupt status, mask, and clear bits for RX/TX reset/request, rate, pstate, adaptation, phase calibration, lane loopback, DCC on-demand, and TX request events.
- PMA lane/supervisor/TX/RX override values, RTUNE, MPHY controls, RX adaptation override output, TX/RX FSM status, TX clock status, RX LOS/data-enable/off-cancel/adaptation continuation status.
- Always-on lane analog calibration/adaptation state: AFE/DFE offsets, adaptation codes, DFE tap status, slicer control, signal-detect filter/calibration/code fields, PMA squelch/VREF/termination overrides, DCC calibration code banks, MPLL disable/background controls, firmware adaptation/calibration payloads, and lane transceiver mode.

Most fields are 16-bit register subfields with masks ending in `L`, including many high-bit masks such as `0x8000L`. Some fields are full-width 16-bit payloads (`0xFFFFL`) for bank address/data or firmware calibration values.

## Dependencies

- The matching address/index API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. This chunk's field macros correspond to `ixDPCSSYS_CR1_RAWLANE*` and `ixDPCSSYS_CR1_RAWAONLANE*` register index macros there.
- Runtime consumers depend on AMDGPU/DC register access helpers that expect the generated `__SHIFT` and `_MASK` naming convention and combine these field constants with offset/index constants.
- The semantic source of truth for reset values, legal values, access type, write-one-to-clear behavior, polling requirements, and power/clock sequencing is not present in this header. Those details must come from the hardware register database/specification or from the AMDGPU display code paths that use these constants.
- Neighboring chunks are needed for the include guard, license/provenance, complete lane 2 context before line 26799, and the rest of raw always-on lane 2 and later lane/register families after line 29278.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Numeric errors in a mask or shift can silently misprogram hardware while still compiling.
- Shift/mask pairs must stay matched by exact register and field prefix. Similar lane 0/1/2/3 names make copy/paste mistakes hard to detect by inspection.
- Repetition across `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` is intentional; each prefix selects a distinct lane instance. Apparent duplicate field layouts should not be deduplicated manually in this header.
- Status, mask, override-enable, override-value, and clear fields are semantically different even when they use adjacent or identical bit positions in related registers.
- Reserved fields are still defined with masks and should generally be preserved during read/modify/write unless a hardware sequence explicitly requires writing them.
- Boundary incompleteness matters: this chunk starts after the shifts for `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and ends before the masks for `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.
- The `L` integer suffix and high-bit 16-bit masks rely on consumers treating these as hardware bit masks, not signed arithmetic values.
- This header does not encode whether a field is read-only, write-only, sticky, latched, write-one-to-clear, protected by a lock bit, or valid only under certain clock/power states.

## Unresolved Cross-Chunk References

- Previous chunk needed for the beginning of `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and the broader CR1 raw lane 2 PCS/FSM/PMA context.
- Previous file chunks are needed for the include guard and generated-header metadata.
- Subsequent chunk needed for the remaining `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG` masks and the following raw always-on lane 2 or lane 3 groups.
- `dpcs_3_1_4_offset.h` is required to map the field macros in this chunk to concrete `ixDPCSSYS_CR1_*` register indices.
- Driver implementation files outside this header are required to determine which fields are actively used, which values are legal for each field, and which status/IRQ bits require explicit clear or polling sequences.


### chunk_869d3ff72752_0013 lines 29279-31731

# Chunk Research: chunk_869d3ff72752_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 29279-31731

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 shift/mask header. It contains C preprocessor constants for DPCSSYS CR1 bitfields, not executable logic. The visible lines define `__SHIFT` and `_MASK` macros for 16-bit-looking PHY/register fields in RAWAON lane, supervisor, and LANEX blocks.

The range contains 2,136 `#define` directives and 317 register-comment anchors. Major visible groups are:

- The tail of `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.
- Full `DPCSSYS_CR1_RAWAONLANE3_DIG_*` field definitions for lane 3 RX adaptation, DFE, signal detect, DCC, firmware config, override/status, and lane mode registers.
- A parallel `DPCSSYS_CR1_RAWAONLANEX_DIG_*` group with the same generic lane-X RAWAON field pattern.
- `DPCSSYS_CR1_SUPX_DIG_*` and `DPCSSYS_CR1_SUPX_ANA_*` supervisor/PLL fields for reference clocks, MPLLA/MPLLB overrides, SSC values, charge pump controls, ASIC input/status views, bandgap, prescaler, RTUNE, MPLL power control, timers, calibration, analog override outputs, and PMIX outputs.
- `DPCSSYS_CR1_LANEX_DIG_*` ASIC override/input/output fields for lane, TX, RX, RX EQ, RX CDR/VCO, OCLA, and TX power-state/power-up timing registers.

The chunk begins inside an existing register definition and ends after only the first field of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, so both boundaries require neighboring chunks for complete register coverage.

## APIs And Data Defined

The public API surface is macro data. Each field uses the generated naming form:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` for the bit position.
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK` for the field mask.

These macros are consumed together with `dpcs_3_1_4_offset.h`, whose `ixDPCSSYS_CR1_*` constants name the corresponding indirect DPCS registers. This chunk does not define register offsets, base indices, structs, enums, functions, or inline helpers.

Important field families visible in the chunk include:

- RX adaptation/readback values: `IQ_ADPT_VAL`, `ATT_ADPT_VAL`, `VGA_ADPT_VAL`, `CTLE_BOOST_ADPT_VAL`, `CTLE_POLE_ADPT_VAL`, `DFE_TAP*_ADPT_VAL`, adaptation done/status, slicer controls, phase adjust, and FOM-related fields.
- Fast/calibration controls: `FAST_RX_*`, `FAST_TX_*`, `FAST_SUP`, `FAST_FLAGS_2`, lane common calibration for MPLL/RCAL, RX signal detect calibration/filter/codes, VREFGEN and DCC calibration code fields.
- Override and ASIC interface fields: `*_OVRD_IN`, `*_OVRD_OUT`, `*_ASIC_IN`, and `*_ASIC_OUT` macros for TX/RX power, reset, clock, data, lane master, repeater, shift/ack, equalizer, detect, termination, PWM, and CDR/VCO controls.
- Supervisor PLL and clock controls: reference clock overrides, MPLLA/MPLLB divided and HDMI clocks, MPLLA/MPLLB analog override inputs, SSC peak/stepsize, CP/CP_GS, supervisor override outputs, level controls, bandgap, RTUNE, MPLL power control status/timers/calibration, and analog DAC/status outputs.
- LANEX TX power sequencing: P0, P0S, P1, P2 state bitfields and early TX power-up timers.

Many registers expose paired value and override-enable fields. For example, supervisor and LANEX override registers repeatedly define a hardware value bitfield followed by an `*_OVRD_EN` or similar enable mask that controls whether the override is active.

## Control Flow

There is no runtime control flow in this chunk. It is a generated macro table used by later C macro expansion.

The typical consuming flow is:

1. DCN 3.1.4 resource code includes `dpcs_3_1_4_offset.h` and this `dpcs_3_1_4_sh_mask.h`.
2. Register helper macros select an indirect DPCS register address from the offset header.
3. Field helper macros use this header's `__SHIFT` and `_MASK` constants to compose, extract, or update individual bitfields.
4. The resulting values are passed to MMIO or indirect DPCS access helpers in display initialization, link/PHY setup, clock/PLL configuration, or diagnostics.

Incorrect shift/mask data affects control flow indirectly: callers may still compile and execute, but branch conditions based on status fields or writes to enable/override fields can target the wrong bit.

## State And Data Effects

The chunk has no mutable program state and performs no reads or writes by itself. Its constants describe hardware register layout for DPCS CR1 state.

Hardware state represented by these fields includes RAWAON lane 3 and lane-X RX adaptation state, DFE/CTLE/VGA/IQ calibration values, RX signal-detect filtering and calibration, TX DCC controls, firmware configuration bits, lane transceiver mode, supervisor reference clock and PLL controls, MPLL lock/calibration/timer state, analog bandgap and RTUNE controls, LANEX TX/RX override paths, and TX power-state/power-up sequencing.

Reserved-field macros are common. They are part of the generated register contract and are useful for full-register masks, validation, and documentation, but consumers should not treat them as stable programmable features.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this file together with `dpcs_3_1_4_offset.h`, `dcn_3_1_4_offset.h`, and `dcn_3_1_4_sh_mask.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; it supplies the `ixDPCSSYS_CR1_*` register identifiers that correspond to the shift/mask macros in this chunk.
- Field update/extraction depends on AMD display register helper macros from `reg_helper.h` and local DCN 3.1.4 resource initialization patterns.
- Hardware meaning depends on the generated DPCS register database. This header gives bit positions and masks but not higher-level sequencing rules.
- Neighboring DPCS revision headers are comparison references only; this file is the DPCS 3.1.4 field-layout contract used by the visible DCN 3.1.4 include path.

## Risks And Invariants

- Numeric fidelity is the key invariant. A changed `__SHIFT` or `_MASK` can silently corrupt bitfield writes or status reads while preserving compilation.
- Shift and mask macros for a field must agree. For example, a field shifted by `0xa` should have a mask covering the expected bits at that position.
- Instance prefixes encode hardware topology. `RAWAONLANE3` names a concrete lane, while `RAWAONLANEX`/`LANEX` names generic lane-X register patterns; mixing them can target the wrong indirect address or field set.
- Many fields are single-bit enable/override controls adjacent to value fields. Accidentally using an enable mask as a value mask, or vice versa, can force hardware override behavior rather than merely setting a value.
- Full-width `VAL_MASK` definitions such as `0xFFFFL` are intentional for raw adaptation-control words and should not be reduced just because other fields are narrower.
- `RESERVED_*` masks should normally be preserved or avoided according to existing helper conventions. Treating reserved bits as feature bits is a hardware-compatibility risk.
- The file is generated. Manual edits are high risk unless they are backed by the authoritative register source or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 29279 contain the start of `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`, including the comment anchor and the shift macros for `RX_SIGDET_HF_FILTER_COUNTER`, `RX_SIGDET_LF_FILTER_COUNTER`, and `RX_SIGDET_LF_HOLD`.
- `DPCSSYS_CR1_RAWAONLANE2_DIG_TX_DCC_CONFIG` appears as a comment-only anchor at line 29284 in this chunk; any actual field definitions, if present in the generated source, must be resolved from adjacent chunks.
- Lines after 31731 contain the rest of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, including `TX_VBOOST_DIS_TIME_13`, reserved field definitions, and the masks for the fields whose register starts here.
- Later LANEX TX power-up/down timing registers and any file-level footer/closing include guard are outside this range.
- Runtime users that exercise these fields are outside this header; this chunk only supplies compile-time field layout to those code paths.


### chunk_7d165ddd64ab_0014 lines 31732-34173

# Chunk Research: chunk_7d165ddd64ab_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 31732-34173

## Scope

This chunk is a generated AMD DPCS 3.1.4 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register and address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct MMIO accesses in this range.

The visible API surface is the generated macro namespace for DPCS indirect register fields. Consumers pair these `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros with matching `ix...` register-offset macros from `dpcs_3_1_4_offset.h` and with AMDGPU display register helpers. The only direct include found in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.

This range contains 2,143 `#define` lines, 297 comment lines, and 2 blank lines. It starts inside `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, after one field shift from that register, and ends at `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_4`.

## APIs And Register Blocks

### CR1 lane TX power, DCC, clock alignment, and LBERT

Lines 31732-31805 finish the tail of TX power-up timing and define TX-side lane controls:

- `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3` through `_5`: TX VCM hold, VBOOST disable, RX-detect, reset, serial-enable, and fast RX-detect timing fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_DCC_CR_BANK_ADDR`, `_DATA`, `_DCC_DAC_CTRL`, `_DCC_DAC_RANGE`, `_DCC_DAC_SEL`, `_DCC_DAC_ACK`, and `_DCC_DAC_ADDR`: DCC/DAC indirect address, data, selector, request, update, bin-hot, and acknowledge fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_CLK_ALIGN_TX_CTL_0`: 16b/20b two-UI shift counts and FIFO bypass.
- `DPCSSYS_CR1_LANEX_DIG_TX_LBERT_CTL`: TX link BERT mode, error trigger, and pattern fields.

These macros expose TX lane bring-up timing, DCC calibration access, TX clock alignment, and test-pattern controls. The first field of `TX_PWRUP_TIME_3` is outside the requested range.

### CR1 lane RX power, VCO calibration, CDR, DPLL, and adaptation

Lines 31806-32564 cover RX-side digital control and status:

- `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, and `P2`: repeated RX power-state bit layouts for analog AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable fields.
- `RX_PWRCTL_RX_PWRUP_TIME_1` through `_3`: RX AFE, VREG, clock, fast-start, rate, CDR, deserializer enable/disable timing fields.
- `RX_VCOCAL_RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`: VCO calibration control, startup/update/settle timing, count/status, high/low-frequency indication, tune values, and calibration-done flags.
- `RX_RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, and `RX_LBERT_ERR`: alignment mask, RX BERT mode/compare controls, error counters, and error pattern windows.
- `RX_CDR_CDR_CTL_0` through `_4` and `RX_CDR_STAT`: CDR frequency load, fractional frequency, update, enable, lock, calibration, and control fields.
- `RX_DPLL_FREQ` and `RX_DPLL_FREQ_BOUND_0/_1`: DPLL frequency and bound thresholds.
- `RX_ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, and status registers: adaptation-mode settings for ATT, VGA, CTLE, DFE taps, IQ/phase workarounds, continuous adaptation, polarity, reset, acknowledge, and adaptation step/status values.
- DFE/slicer/DAC support registers such as `DFE_DATA_EVEN_VDAC_OFST`, `DFE_DATA_ODD_VDAC_OFST`, `RX_SLICER_CTRL_EVEN/ODD`, `DFE_ERROR_*`, `ERROR_SLICER_LEVEL`, `ADPT_RESET`, and `DAC_CTRL_SEL_*`.

The repeated RX power-state definitions form a compile-time contract for software selecting or inspecting lane power states; the adaptation and calibration fields expose low-level receiver tuning knobs and status.

### CR1 lane RX statistics and MPHY controls

Lines 32565-32904 define RX statistic comparators, counters, and MPHY low-speed control:

- `RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `_5`, `STAT_CTL0` through `_2`, `SMPL_CNT1`, `STAT_CNT_0` through `_6`, `CAL_COMP_CLK_CTL`, and `STAT_STOP`: data masks, match values, statistic modes, sample count, clock control, stop control, and multi-word statistic counters.
- `MPHY_RX_PWM_CTL`, `MPHY_RX_TERM_LS_CTL`, and `MPHY_RX_ANA_PWM_CLK_STABLE_CNT`: MPHY RX PWM, low-speed termination, and analog PWM clock-stability fields.

These definitions are status/instrumentation oriented. The header does not define how samples are armed, when counters latch, or whether stop bits are edge-sensitive.

### CR1 lane analog TX/RX override and measurement registers

Lines 32905-33349 expose digital-to-analog override outputs and analog lane fields:

- `DIG_ANA_TX_OVRD_OUT`, `ANA_TX_TERM_CODE_OVRD_OUT`, `ANA_TX_TERM_CODE_CLK_OVRD_OUT`, `ANA_TX_EQ_OVRD_OUT_0` through `_5`, and `ANA_TX_DCC_DAC_OVRD_OUT*`: TX enable, VBOOST, common-mode, reset, electrical-idle, impedance, EQ, de-emphasis, termination, DCC DAC, and related override fields.
- `DIG_ANA_RX_CTL_OVRD_OUT`, `ANA_RX_PWR_OVRD_OUT`, `ANA_RX_VCO_OVRD_OUT_0` through `_2`, `ANA_RX_CAL`, `ANA_RX_DAC_CTRL`, `ANA_RX_DAC_CTRL_OVRD`, `ANA_RX_DAC_CTRL_SEL`, `ANA_RX_AFE_*`, `ANA_RX_SCOPE`, `ANA_RX_SLICER_CTRL`, IQ/phase/sense/calibration registers, and `ANA_STATUS_0/_1`: RX analog power, CDR, VCO, calibration, attenuation, VGA, CTLE, slicer, phase, and live status fields.
- `LANEX_ANA_TX_*` and `LANEX_ANA_RX_*`: direct analog TX/RX measurement, power override, alternate bus, ATB, termination, miscellaneous TX, RX clock/CDR/deserializer/slicer/power/squelch/calibration, and measurement fields.

These macros are especially hardware-sensitive because many fields represent override values and override-enable bits for analog PHY behavior.

### CR1 raw lane PCS/PMA crossbar, FSM, IRQ, TX/RX control

Lines 33350-34038 cover the raw-lane digital PCS/PMA interface and lane controller:

- `RAWLANEX_DIG_PCS_XF_TX_*` and `RX_*`: PCS TX/RX override inputs/outputs, PCS sideband inputs/outputs, data enable, loopback, async data, reset, pstate, rate, valid, electrical-idle, loss-of-signal, LFPS, adaptation request, CDR lock, off-cancel, and FOM/direction fields.
- `RAWLANEX_DIG_PCS_XF_LANE_NUMBER`, reserved registers, ATE override registers, RX EQ delta/IQ overrides, TX/RX termination control, RX phase-2 calibration, and master MPLL loop controls.
- `RAWLANEX_DIG_FSM_*`: FSM override, memory/status monitors, fast startup/adaptation/calibration bypass controls, fast TX/RX events, common calibration status, continuous adaptation/calibration status, flags, CR lock, TX DCC flags/status, OCLA controls, EQ update flag, RCAL status, and RX IQ phase offset.
- `RAWLANEX_DIG_IRQ_CTL_*`: reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/loopback/DCC/TX IRQ status, clear, and mask registers.
- `RAWLANEX_DIG_PMA_XF_*`: lane, supervisor, TX, RX, MPHY, RTUNE, and RX adaptation PMA override/input/output fields.
- `RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, DCC continuous status, LOS mask, RX data enable override, off-cancel/adaptation continuous status, and OCLA fields.

This part of the chunk defines the bit-level API for PCS/PMA lane exchange, internal state-machine diagnostics, and lane-level interrupt status/masking.

### CR2 supervisor refclock and MPLLA start

Lines 34040-34173 switch to `// addressBlock: dpcssys_cr2_rdpcstxcrind` and begin supervisor/common-clock controls:

- `DPCSSYS_CR2_SUP_DIG_IDCODE_LO` and `_HI` appear as comments only; no shifts or masks are emitted in this range.
- `REFCLK_OVRD_IN`: reference clock enable, pad selection, reference-clock range, bandgap enable, HDMI mode, and supervisor pre-high-power override fields.
- `MPLLA_DIV_CLK_OVRD_IN`, `MPLLA_HDMI_CLK_OVRD_IN`, `MPLLB_DIV_CLK_OVRD_IN`, and `MPLLB_HDMI_CLK_OVRD_IN`: MPLL A/B divider clock enable, multiplier, HDMI pixel/divider values, and override enable fields.
- `MPLLA_OVRD_IN_0` through `_2`: MPLLA enable, DIV5 clock, TX clock divider, override enable, V2I, standby, VCO frequency, force calibration, fractional-N enable, clock-sync override, SSC, PMIX, word-div2, and fractional config update fields.
- `MPLLA_SSC_PEAK_1/_2` and `MPLLA_SSC_STEPSIZE_1/_2`: split spread-spectrum peak and step-size fields.
- `MPLLA_OVRD_IN_3` and `_4`: fractional-N quotient and remainder fields.

The CR2 block continues immediately after this chunk with `MPLLA_OVRD_IN_5` and charge-pump/MPLLB fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by AMDGPU display code that includes this header, combines these masks and shifts with DPCS offset macros, and performs register reads/writes through helper layers.

The implicit hardware flows represented by field names include:

- TX lane power-up: program VCM/VBOOST/RX-detect/reset/serial-enable timings, optionally access DCC DAC banks, then align TX clocks or run TX LBERT tests.
- RX lane power-up and calibration: choose RX power-state fields, enable AFE/VREG/clock/deserializer/CDR/VCO controls, program startup/calibration timings, and read VCO/CDR/DPLL lock or frequency status.
- RX adaptation: configure ATT/VGA/CTLE/DFE adaptation modes, issue resets or overrides, and inspect status/tap/slicer/DAC fields.
- RX statistics: set data masks and match/statistic controls, run sample counters, and stop/read multi-word statistic results.
- Analog override/measurement: drive or inspect TX/RX analog override fields, termination codes, EQ values, calibration controls, and analog status.
- Raw lane PCS/PMA/FSM/IRQ handling: override PCS/PMA signals, monitor FSM states, clear or mask lane interrupts, and read fast-calibration/adaptation status.
- Supervisor PLL setup: select refclock behavior, MPLL divider/HDMI modes, MPLLA fractional/SSC parameters, and related override bits.

Ordering rules, polling loops, write-one-to-clear behavior, reset timing, and analog safety constraints are not encoded in this generated header.

## State

This chunk defines immutable compile-time constants. Runtime state represented by the constants includes:

- Configuration state: TX/RX power timings, power-state enables, DCC DAC controls, clock alignment, BERT modes, CDR/DPLL bounds, adaptation modes, statistic match/mask controls, analog override values, PCS/PMA override enables, IRQ masks, refclock settings, and MPLLA/MPLLB divider or fractional settings.
- Live status state: VCO calibration status, CDR lock/status, LBERT errors, DPLL frequency, adaptation/DFE/slicer status, statistic counters, analog status, PCS/PMA sideband state, FSM monitors, DCC status, continuous adaptation/off-cancel status, and MPLL-related status carried in adjacent supervisor registers.
- Interrupt/clear state: lane RX reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/loopback IRQ status, corresponding clear fields, DCC on-demand IRQ, TX reset/request IRQ status, and IRQ mask fields.
- Data/value windows: DCC bank address/data, statistic counters, analog measurement/ATB fields, TX/RX EQ and termination values, VCO/DPLL frequency values, adaptation DAC/slicer values, and MPLLA fractional/SSC split fields.

The macros are untyped preprocessor constants with `L`-suffixed hexadecimal masks. Callers must use a register access type wide enough for the target register and must pair each field with the correct register and ASIC generation.

## Dependencies

- Depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` for matching indirect register addresses such as `ixDPCSSYS_CR1_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0` and `ixDPCSSYS_CR2_SUP_DIG_REFCLK_OVRD_IN`.
- Depends on AMDGPU display register-helper conventions that paste or otherwise associate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names with register access code.
- Depends on `dcn314_resource.c` and related DCN 3.1.4 display initialization/resource code to include the DPCS offset and mask headers. No direct text references to the specific field macros in this chunk were found under `display/`, suggesting use is indirect, generated, table-driven, or reserved for future hardware paths.
- Depends on hardware register specifications for DPCS 3.1.4. This file should be treated as generated hardware-description data rather than hand-maintained logic.
- Depends on adjacent chunks for complete boundary registers and for the rest of the CR2 supervisor MPLL block.

## Risks

- Boundary registers are incomplete in this chunk. `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3__TX_VCM_HOLD_TIME_17_15__SHIFT` is just before line 31732, while `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5` begins immediately after line 34173.
- Generated field names include many `RESERVED_*` and override-enable fields. Writing reserved bits or enabling analog overrides with incorrect values can alter PHY behavior even though the code compiles cleanly.
- The chunk mixes multiple conceptual domains: TX/RX power timing, analog calibration, PCS/PMA sideband, FSM/IRQ, and supervisor PLL controls. Misusing a mask with the wrong indirect address can silently target unrelated hardware fields.
- Several fields are status, clear, request, reset, update, or acknowledge bits. Their side effects and write semantics are not visible from the mask names.
- RX adaptation, CDR/DPLL, VCO calibration, DCC DAC, and MPLL fractional/SSC fields are timing- and analog-sensitive. Incorrect programming may cause intermittent link training, display PHY, HDMI/DP clocking, or resume failures rather than deterministic software errors.
- Similar DPCS versions have same-named registers with different widths or masks. For example, later `dpcs_4_2_3_sh_mask.h` shifts `REF_CLK_RANGE_OVRD_EN` differently, so cross-generation reuse of these constants is unsafe.
- Full-width and high-bit masks such as `0xFFFFL` and `0x8000L` assume correct unsigned-style bit handling in callers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3` is outside this chunk at line 31731, and earlier TX power-up timing registers `_1` and `_2` are immediately above the requested range.
- The CR1 address-block declaration for this lane block appears before this chunk; this range only shows the later continuation and the transition to CR2.
- The CR2 supervisor block continues after line 34173 with `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5`, MPLLA charge-pump/gear-shift fields, and MPLLB controls.
- Exact users, sequencing, delays, side effects, and initialization policy for the TX/RX lane, PCS/PMA, IRQ, and MPLL fields must be resolved in the display resource/link/PHY code that consumes these generated macros.


### chunk_29b86434d083_0015 lines 34174-36583

# Chunk Research: chunk_29b86434d083_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 34174-36583

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header section for `DPCSSYS_CR2` register fields. It contains only preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped by register comments. There are no C functions, structs, executable statements, local variables, or runtime branches in this slice.

The range starts inside the CR2 supervisor/MPLL register block at `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5` and ends inside the lane 1 RX VCO calibration register `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`. Because both boundaries are chunk boundaries rather than semantic file boundaries, adjacent chunks are needed for the complete surrounding register family.

## API Surface

The exported API is the macro namespace itself. Each register field is represented as:

- `DPCSSYS_CR2_<register>__<field>__SHIFT`, the bit offset used when packing or extracting the field.
- `DPCSSYS_CR2_<register>__<field>_MASK`, the bit mask for the same field.

The chunk covers these major macro families:

- CR2 supervisor digital MPLL A/B controls: fractional numerator/denominator pieces, charge pump proportional/integral controls, gear-shift charge-pump override bits, PLL enable/divider/VCO/standby/calibration fields, spread-spectrum clocking peak and step size fields.
- CR2 supervisor override, prescaler, bandgap, RTUNE, and analog-status fields: prescaler and reference clock divider controls, RTUNE request/acknowledge and calibration code fields, bandgap and reference clock power-up timing, MPLL analog override outputs, and PMIX override fields.
- CR2 lane 0 digital/analog TX/RX fields: lane override input/output fields, TX ASIC input and override fields, TX power-state controls for P0/P0S/P1/P2, TX power-up timers, DCC DAC control/range/select/ack/address fields, TX clock alignment, LBERT controls, RX statistic match/count/control fields, analog TX override/equalization/status fields, and low-level analog TX measurement/power/reserved fields.
- CR2 lane 1 digital/analog TX/RX fields: lane, TX, and RX ASIC input/output fields; RX EQ and CDR/VCO ASIC controls; TX override and OCLA fields; TX power-state and timing controls; DCC DAC controls; TX clock alignment and LBERT controls; RX power-state P0/P0S/P1/P2 controls; RX power-up timing; and the beginning of RX VCO calibration controls.

Most masks in this slice are 16-bit values with an `L` suffix, matching the DPCS indirect register width used by this generated header section.

## Control Flow

There is no direct control flow. The macros are consumed at compile time by AMD display driver code that builds register shift/mask tables and by register helper macros that later perform MMIO or indirect register bitfield operations.

Observed include path:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs_3_1_4_offset.h` and this `dpcs_3_1_4_sh_mask.h`.
- That resource file instantiates `le_shift` and `le_mask` using `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines the higher-level `DPCS_DCN31_MASK_SH_LIST` field list used by DCN 3.1 link encoder resources.

The CR2 macros in this chunk are lower-level generated register-field constants. Some of the hardware concepts map to higher-level RDPCSTX field names used by link encoder code, but this chunk itself does not define the table construction macros or the register access helpers.

## State and Data Model

The state represented here is hardware register state, not software-owned mutable state. The macros describe how individual bits within CR2 DPCS supervisor and lane registers are encoded:

- Enable/state fields gate PLLs, analog blocks, TX/RX clocks, data paths, calibration logic, and override paths.
- Timing fields encode power-up, stable-clock, calibration, RX AFE/VREG/clock/CDR/DESER, and TX power sequencing delays.
- Fractional PLL and SSC fields encode MPLLB and partial MPLLA clocking parameters.
- Override-enable fields pair with override-value fields throughout the supervisor, lane, TX, RX, and analog blocks.
- Reserved fields are explicitly named and masked, which preserves the generated register layout but also makes accidental writes to reserved bits possible if callers do not mask values carefully.

## Dependencies

Direct dependencies visible from this chunk are minimal:

- It depends on the file-level include guard `_dpcs_3_1_4_SH_MASK_HEADER` opened earlier in the same header.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, which supplies register addresses such as `ixDPCSSYS_CR2_*`; this chunk supplies only bit positions and masks.
- It is selected by DCN 3.1.4 resource code through `dcn314_resource.c`; later ASIC headers contain similar CR2 field definitions with the same naming pattern.
- Runtime access depends on AMD display register helper macros and link encoder resource structures outside this chunk.

There are no library, kernel subsystem, allocation, locking, or error-handling dependencies inside the macro slice itself.

## Risks

- Generated-header drift is the main risk: if a mask or shift does not match the ASIC register specification, all consumers using that field will read or write the wrong hardware bits.
- Many registers contain value/enable pairs. A caller that sets an override value without the corresponding override-enable bit, or enables override with stale value bits, can misconfigure PLL, TX/RX, RTUNE, or analog behavior.
- Reserved masks are present as normal exported constants. Callers must avoid writing arbitrary packed values that include reserved bits unless hardware documentation explicitly permits it.
- The line range ends mid-register for `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, so a report or tool that treats this chunk alone as complete would miss the remaining fields and masks for that register.
- Lane 0 and lane 1 sections are repetitive but not identical; copy/paste assumptions across lanes could miss lane-specific RX fields that appear for lane 1 in this range.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of the CR2 supervisor MPLLA block before `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5`.
- The following chunk is needed to complete `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1` and the rest of lane 1 RX VCO calibration/status definitions.
- Whole-file context is needed to determine all CR0/CR1/CR2/other address-block coverage and to correlate every `_MASK` macro with its paired `ix...` offset macro.
- Consumer-level semantics require cross-referencing AMD display link encoder code and the generated offset header; this chunk alone only defines bit encodings.


### chunk_5fc724eff963_0016 lines 36584-39011

# Chunk Research: chunk_5fc724eff963_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 36584-39011

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header slice. It contains only C preprocessor field macros for `DPCSSYS_CR2` lane registers: `<register>__<field>__SHIFT` constants and `<register>__<field>_MASK` constants. There are no functions, structs, enums, conditionals, register offsets, or executable statements in this range.

The range starts mid-register in lane 1, at the tail of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, and then covers the remainder of lane 1 field definitions through analog RX ATB measurement reserved fields. It switches to lane 2 at line 37584 and covers lane 2 digital ASIC override/status fields, TX/RX power and calibration fields, RX adaptation/statistics fields, MPHY RX fields, and the beginning of analog TX override/EQ fields. The range ends at `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_3`; subsequent lane 2 analog TX/RX field definitions are outside this chunk.

Within the requested lines there are 2,155 `#define` lines, 273 generated register comment markers, and 268 unique register macro prefixes visible.

## APIs And Exports

The exported API surface is macro-only:

- `DPCSSYS_CR2_LANE{1,2}_...__FIELD__SHIFT` gives the bit index for a field within a 16-bit DPCS register.
- `DPCSSYS_CR2_LANE{1,2}_...__FIELD_MASK` gives the already-positioned field mask, usually with an `L` integer suffix.
- `//DPCSSYS_...` comments group the generated field macros by hardware register but do not compile into symbols.

Major visible export groups:

- Lines 36584-36654: lane 1 RX VCO calibration controls, timing, and status fields, including continuous calibration enable, calibration reset/status, DPLL calibration gain, VCO counter/frequency tune, and calibration done/up/correct indicators. The first visible register is partial.
- Lines 36655-36746: lane 1 RX alignment, LBERT, CDR, DPLL frequency, and DPLL frequency-bound fields.
- Lines 36747-37120: lane 1 RX adaptation controller and statistics fields: adaptation timing/configuration, CTLE/DFE/slicer override/status fields, adaptation reset, DAC control selection, CR bank address/data, match controls, statistic counter enables, sample counters, counter results, and stop/control fields.
- Lines 37121-37583: lane 1 MPHY RX and analog TX/RX field masks: PWM/termination/stable-clock fields, TX analog override, termination, EQ, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/phase/status/sigdet fields, TX DCC fields, and several analog-only reserved measurement fields.
- Lines 37584-38045: lane 2 digital ASIC override and ASIC-observed fields for lane loopback, TX override inputs/outputs, RX override inputs/outputs, EQ override inputs, CDR/VCO ASIC inputs, OCLA control, and additional TX/RX override groups.
- Lines 38046-38230: lane 2 TX power state, power-up timing, DCC CR bank/DAC control, TX clock align, and TX LBERT fields.
- Lines 38231-38545: lane 2 RX power state, RX power-up timing, VCO calibration controls/timing/status, RX alignment, LBERT, CDR, and DPLL fields.
- Lines 38546-38936: lane 2 RX adaptation, statistic, and MPHY RX fields. These mirror the lane 1 adaptation/statistics field layout with `LANE2` prefixes.
- Lines 38937-39011: lane 2 analog TX override, termination, termination clock, and EQ override fields through `DIG_ANA_TX_EQ_OVRD_OUT_3`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative generated metadata:

1. A comment names a DPCS hardware register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the same fields as positioned masks.
4. The generated order follows the hardware register map and repeats similar lane-local blocks for lane 1 and lane 2.

Runtime behavior is entirely external. Driver code includes this header, combines these field macros with the matching DPCS 3.1.4 register-offset header, and performs MMIO or indirect register operations through AMDGPU/DC register helpers.

## State Model

These macros describe hardware-visible register fields rather than software-owned state.

The lane 1 portion models receive-side clock/data recovery and calibration state, adaptation state, statistic collection, analog override state, and analog status fields. Important state domains include RX VCO calibration sequencing, DPLL frequency bounds, CDR gain/phase controls, AFE/DFE/CTLE adaptation configuration and status, statistic-match/count windows, MPHY RX low-speed/PWM controls, TX/RX analog override enables and values, signal-detect override outputs, and TX DCC DAC controls.

The lane 2 portion starts earlier in the lane lifecycle than the lane 1 portion in this chunk. It includes digital ASIC override inputs and observed ASIC inputs/outputs, TX and RX power-state definitions (`P0`, `P0S`, `P1`, `P2`), power-up timing, TX DCC DAC control, lane-2 VCO calibration, CDR/DPLL, RX adaptation/statistics, MPHY RX controls, and initial analog TX override/EQ fields.

Several fields are explicit control bits or enables (`*_OVRD_EN`, `*_RESET`, `*_RST`, `*_EN`, `SKIP_*`, `START_*`, `STAT_CNT_*_EN`). Others expose readback/status bits (`*_STATUS`, `*_DONE`, `*_ACK`, `*_ASIC_IN`, `*_ASIC_OUT`, `*_STAT`, `*_CORRECT`, `*_UP`). The header does not indicate access permissions, reset values, latch behavior, or whether status bits are clear-on-read/write-one-to-clear.

## Dependencies

This chunk has no local include dependencies inside the requested line range. Its practical dependencies are external:

- The file prologue and include guard earlier in `dpcs_3_1_4_sh_mask.h`.
- The matching DPCS 3.1.4 offset/address header, which supplies register addresses for these shift/mask field definitions.
- AMDGPU/DC register helpers that know how to apply field masks and shifts to hardware register reads/writes.
- Hardware-generated register metadata for DPCS 3.1.4, which is the source of truth for lane numbering, reserved fields, field widths, and repeated lane layouts.
- Neighboring lane chunks and sibling ASIC revision headers for confirming whether lane 1 and lane 2 field layouts intentionally match other lanes or have per-lane differences.

## Risks And Fragility

- Boundary incompleteness: line 36584 starts after the first three shift definitions for `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, and the grouping comment for that register is outside the chunk.
- Boundary incompleteness at the end: line 39011 finishes `LANE2_DIG_ANA_TX_EQ_OVRD_OUT_3`, but `OUT_4`, `OUT_5`, and subsequent lane 2 analog RX definitions continue after the requested range.
- The lane 1 and lane 2 blocks are highly repetitive. A copy/paste or scripted substitution error can silently address the wrong lane because many field names and masks are otherwise identical except for `LANE1` versus `LANE2`.
- Many registers expose override bits and enable gates. Setting value fields without the corresponding `*_OVRD_EN`, `EN`, or load/clock bit may have no effect; setting enable/reset/skip fields at the wrong time may disrupt PHY calibration or link training.
- Reserved fields are explicitly generated with masks. Consumers should not treat these masks as safe writable fields; reserved-bit preservation likely depends on read-modify-write behavior outside this header.
- Some logical values are split across multiple registers, such as analog TX EQ pull/pre/post controls and VCO calibration/status fields. Consumers must preserve ordering and combine fields consistently across those registers.
- Banked/indexed paths are visible (`CR_BANK_ADDR`/`CR_BANK_DATA`, DCC CR bank fields). Correct access sequencing is not encoded by these macros.
- Statistic and sample-count registers include done bits and multiple counter enables. The header does not document whether counters are synchronous, latched, self-clearing, or need a stop/pause sequence before reading.
- All masks are literal constants, mostly 16-bit. Incorrect type promotion or use with helpers expecting unshifted masks could produce bad writes; callers must use the AMD field-helper convention expected by this generated header.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, including its comment and shift definitions for bits 0-2, is outside this range.
- Previous chunk: earlier lane 1 DPCS blocks and any lane 0 definitions are not visible here, so full cross-lane symmetry cannot be verified from this chunk alone.
- Next chunk: lane 2 analog TX EQ `OUT_4`/`OUT_5` and analog RX override/control/status fields continue after line 39011.
- Companion offset header: the register addresses corresponding to these field macros are not present in this `*_sh_mask.h` slice.
- Driver call sites: the exact AMDGPU/DC code paths that program DPCS CR2 lane 1 and lane 2 registers, including required sequencing around resets, calibration, power states, and statistics reads, are not visible in this chunk.
- Hardware documentation: reset values, legal enum meanings, read/write permissions, side effects, and timing requirements for calibration, power-state, override, and statistic fields must be resolved outside this generated header.


### chunk_091486ba31e1_0017 lines 39012-41454

# Chunk Research: chunk_091486ba31e1_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 39012-41454

## Scope

This chunk is a generated AMD DPCS 3.1.4 register bitfield header section. It defines C preprocessor constants for hardware register field shifts and masks, using the pattern:

- `DPCSSYS_CR2_*__FIELD__SHIFT`
- `DPCSSYS_CR2_*__FIELD_MASK`

There are no functions, types, executable statements, or in-file control branches. The API exposed by this chunk is the collection of named bitfield constants consumed by AMDGPU display/PHY code when packing, unpacking, or read-modify-writing 16-bit DPCS/PHY control registers.

## API Surface

The chunk begins mid-register-group with lane 2 analog TX EQ override continuation:

- `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_4` and `_5` define the upper/lower pieces of `TX_ANA_CTRL_LEG_PULL_DIR`.
- The preceding `_OUT_0` through `_OUT_3` definitions are outside this chunk, so callers need adjacent chunk context for the complete lane 2 TX EQ override API.

Lane 2 RX/analog definitions then cover:

- RX control and power override outputs: data rate, word/div4 clocks, DFE taps, adaptation enable, loopback clock, AFE/CDR/deserializer power, fast start, and override enables.
- RX CDR/VCO override controls: VCO enable/startup, CDR frequency tune, VCO counter controls, low-frequency mode, frequency-tune clock, and self-clear-disable bits.
- RX calibration and DAC controls: calibration muxes, LPF bypass, slicer calibration, calibration mode/compare enable, DAC value/selection, and DAC override/update strobes.
- RX AFE/slicer/scope controls: attenuator level, AFE gain, CTLE boost, scope phase/clocking, slicer controls, IQ phase adjustment, IQ sense, AFE update enable, and phase-adjust clocking.
- Status and sideband outputs: lane 2 `DIG_ANA_STATUS_0/1`, RX termination-code override, MPHY override, signal detect override, TX DCC DAC override, and TX fast-start/loopback/ACJTAG bits.
- Analog-only lane 2 TX/RX placeholder or reserved-register masks such as `LANE2_ANA_TX_*` and `LANE2_ANA_RX_*`, mostly exposing `RESERVED_15_8`, `NC7_0`, or similar reserved fields.

Lane 3 definitions start at `DPCSSYS_CR2_LANE3_DIG_ASIC_LANE_OVRD_IN` and include:

- ASIC lane/TX/RX override inputs and outputs, including lane loopback, TX request/reset/disable/data enable, P-state, rate, width, MPLL selection, RX detect request/result, beacon/async signals, VREG bypass, main/pre/post cursor values, and cross-lane/master-lane clock/shift controls.
- Direct ASIC-visible lane input/output fields mirroring the override fields, such as `TX_ASIC_IN_*`, `TX_ASIC_OUT`, `RX_ASIC_OUT_0`, and `LANE_ASIC_IN`.
- TX power-control state registers for P0, P0s, P1, and P2. These expose state-specific analog refgen, VCM hold, clock, reset, serializer, digital clock, data enable, RX detect allowance, VBOOST allowance for P2, and DCC comp calibration enable bits.
- TX power-up timing registers for refgen/clock enable timing, VCM hold timing split across low/high registers, VBOOST disable timing, RX-detect time, reset time, serializer enable time, and skip/fast flags.
- TX DCC bank/DAC access fields: bank address/data, DAC control/range/selection/ack/address.
- TX clock alignment and LBERT fields: FIFO bypass, 16b/20b UI shift counts, LBERT mode, pattern, and error trigger.
- RX statistic/match/count blocks: load value/start, data mask, match controls, statistic control fields, stop controls, sample count, and multiple statistic count registers.
- Lane 3 digital-analog TX override/status blocks: TX analog override bits, termination-code overrides, EQ override fields, status, DCC DAC override, fast start, loopback, ACJTAG, and reserved analog TX register masks.

Common raw DPCS definitions start at `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL`:

- Common PHY reset, MPLLA/MPLLB override controls for word-div2, TX clock dividers, div8/div10 clocks, bandwidth override, SSC range/clock/enables, and fractional-N control.
- Common override/status controls: lane FSM operation extension, common override controls for PLL init-cal disable, RTUNE request, HDMI mode, PWM clock select/enable, MPLL state/off/force-on timing, and bank selection.
- Identification/status/debug placeholders: TX calibration code, SRAM init done, OCLA controls, PCS raw ID marker with no fields in this chunk, and firmware ID code words.
- AON common RTUNE values for RX, TXDN, and TXUP lanes 0-7, with repeated 6-bit RX and 10-bit TX tuning fields plus reserved masks.
- AON common SRAM bootloader/power gating/supply/resistance/reference controls, including SRAM bootloader start/bypass/ROM bits, PMA/PCS power-stable overrides, reset isolate/shutdown/power-good override outputs, SUP override input signals, VREF stats, RES override/asics fields, reference range, and misc configuration.

Raw lane 0 definitions start at `DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`:

- PCS transfer TX/RX override and PCS-visible fields for request, rate, width, P-state, low-power disable, reset, data enable, clock ready, voltage boost, DCC calibration, TX/RX equalization, adaptation, CDR low-frequency mode, and loopback-related signals.
- RX adaptation/equalization helper fields: adaptation ACK/FOM, TX pre/main/post direction outputs, lane number, reserved registers, ATE override, RX EQ delta IQ override, RX/TX termination controls, RX EQ gain/attenuation/DFE/CTLE override, and PH2 calibration request/ack bits.
- Raw lane 0 FSM controls and monitors: FSM jump address/enable, command start, override enable, break, memory address monitor, status monitor, many fast-path RX/TX calibration/adaptation flags, common MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset.
- Raw lane 0 IRQ controls: reset return request, RX reset/request/rate/P-state/adapt request/adapt disable IRQs and clear bits, IRQ masks, lane transceiver mode IRQ, PH2 calibration IRQs, lane RX2TX serial loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQs and clear bits.
- Raw lane 0 PMA transfer fields: lane MPLLA/MPLLB override, supervisor state override, TX/RX request/reset/data enable override paths, loopback overrides, PMA ACK inputs, lane RTUNE request/ack, MPHY/PWM override controls, and RX adaptation IQ phase adjust mapping.

The chunk ends in the middle of `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`: shift definitions and masks for `TX_WAIT_MPLL_OFF_TIME` and P0/P0s/P1/P2 RX-detect allowance are visible, but the next register `TX_CLK_CTL` starts after the line range.

## Control Flow

No runtime control flow exists in this chunk. The effective control flow is deferred to downstream users that combine `*_SHIFT` and `*_MASK` constants into register accesses. Several fields imply hardware sequencing contracts:

- Override pairs follow value/enable or signal/override-enable conventions, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or signal plus `*_OVRD_EN`.
- Self-clearing pulse-style fields are visible in RX VCO, DAC update, AFE update, scope, and phase-adjust controls via `*_SELF_CLEAR_DISABLE` bits.
- Handshake/status pairs are represented by request/ack/result/status fields, such as RX/TX request and ACK, RX detect request/result, RTUNE request/ack, DCC DAC request/ack, PH2 calibration request/ack, and FSM command-ready/status monitors.
- IRQ registers pair event bits with corresponding clear bits and aggregate masks.

## State And Data Model

The state modeled here is hardware register state, not C program state. Important state groups include:

- Per-lane analog state for lane 2 and lane 3 TX/RX PHY controls, equalization, calibration, signal detect, termination, loopback, and status.
- Lane 3 ASIC-facing state, including override values and actual ASIC/PMA-visible input/output bits.
- Common PHY state for PLLs, SSC, fractional-N, RTUNE, power gating, bootloader/SRAM, SUP, PWM, HDMI mode, VREF, and resistance calibration.
- Raw lane 0 PCS/FSM/IRQ/PMA transfer state, including low-level request/ack handshakes and fast calibration/adaptation bypass flags.

Most masks are 16-bit constants ending in `L`. Field widths vary from single-bit flags to split multi-register fields, such as `TX_ANA_CTRL_LEG_PULL_DIR_19_4` plus `_3_0`, `TX_VCM_HOLD_TIME_14_0` plus `_17_15`, and repeated RTUNE value fields.

## Dependencies

This header chunk depends on the surrounding generated register ecosystem:

- Address definitions for these register names are expected in companion headers, likely the matching `*_offset.h` or base-address generated files.
- Callers generally use AMDGPU/DC register helpers/macros to apply these masks and shifts during MMIO access.
- Correct use depends on hardware documentation for DPCS 3.1.4 semantics, reset values, write-one-to-clear behavior, pulse/self-clearing behavior, reserved-bit handling, and ordering between requests and acknowledgements.
- The chunk is line- and namespace-contiguous with adjacent chunks for the same header. Several logical register groups begin before or continue after this range.

## Risks

- Reserved fields are explicitly masked throughout. Callers must preserve reserved bits during writes unless generated accessors or hardware guidance state otherwise.
- Many override registers have separate value and enable bits. Setting an override value without its enable bit, or leaving an enable bit asserted after a diagnostic sequence, can produce confusing PHY state.
- Self-clearing controls expose `*_SELF_CLEAR_DISABLE` bits. Misusing these can turn pulse-style update controls into latched behavior or prevent expected hardware auto-clear sequencing.
- Handshake fields require polling/ordering not represented by this header. Examples include DCC DAC `REQ/ACK`, RTUNE `REQ/ACK`, TX/RX request/ack, PH2 calibration request/ack, and FSM command-ready/status.
- Split fields require coordinated writes across adjacent registers. Partial updates can corrupt EQ direction, VCM timing, VBOOST timing, or other multi-register values.
- IRQ status/clear/mask definitions are present but semantics such as write-one-to-clear are not encoded in the macro names.
- The chunk mixes lane 2 tail definitions, full/partial lane 3 definitions, common raw definitions, and raw lane 0 definitions. Consumers or documentation generators should not infer a single lane domain from the line range.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_0` through `_OUT_3` are immediately before line 39012 and are needed to understand the full lane 2 TX EQ override group.
- Lane 2 analog RX comments with no visible fields, such as `LANE2_ANA_RX_CLK_1`, `CLK_2`, `CDR_DES`, `SLC_CTRL`, `PWR_CTRL2`, and `CAL1`, likely have no fields or have definitions outside this chunk; adjacent chunks should confirm.
- The complete header prologue, include guards, generated-file comments, and any address-register pairing are outside this chunk.
- `DPCSSYS_CR2_RAWCMN_DIG_PCS_RAW_ID_CODE` appears as a comment-only register in this chunk; whether it intentionally has no field macros or is defined elsewhere is unresolved here.
- `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` continues beyond the end of the chunk, and subsequent raw-lane TX control registers begin in the next chunk.


### chunk_4d65c06c01b9_0018 lines 41455-43872

# Chunk Research: chunk_4d65c06c01b9_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 41455-43872

## Scope

This chunk is a generated AMD DPCS 3.1.4 register shift/mask header segment. It contains only C preprocessor definitions and register-name comments. There are no functions, structs, variables, executable statements, loops, or branches.

The range starts inside `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, after most visible `__SHIFT` definitions for that register have already appeared in the previous chunk. It then covers the end of RAWLANE0 digital TX/RX/PCS override fields, a complete large run for RAWLANE1, a complete large run for RAWLANE2 through `PCS_XF_TX_OVRD_IN_2`, and the beginning of RAWLANE3 PCS TX override fields. The chunk ends inside `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, before the remaining mask definitions for that register.

Within the requested line range there are 2,147 `#define` lines and 271 visible register comment blocks. The register namespace is consistently rooted at `DPCSSYS_CR2_RAWLANE*`, indicating DPCS system, clock-recovery group 2, raw-lane digital/PCS/PMA/FSM/IRQ controls.

## API Surface

The exported API is a set of macro constants used by AMDGPU register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros define bit positions and bit masks for 16-bit-looking hardware register fields. Most masks fit inside `0xFFFFL`; fields are packed into low, middle, and high bit ranges and many blocks reserve unused upper bits through `RESERVED_*` masks.

Visible RAWLANE0 coverage is the tail of TX control plus RX control and PCS ATE override/output blocks:

- TX control: `TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `OCLA`, and `UPCS_OCLA`.
- RX control: `RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and `UPCS_OCLA`.
- PCS external interface and ATE override blocks: RX/TX override inputs, master MPLL loop enables, RX VCO/ref load override inputs, RX valid override output, and TX serial-loopback/data/async-data overrides.

RAWLANE1 and RAWLANE2 are the substantive complete lane patterns in this chunk. For each lane, the chunk exposes PCS, FSM, IRQ, PMA, TX control, RX control, and ATE override groups:

- PCS TX/RX interface macros cover TX override inputs, TX PCS inputs/outputs, RX override inputs, RX PCS inputs/outputs, RX adaptation acknowledge/FOM, RX TXPRE/TXMAIN/TXPOST direction controls, lane numbering, reserved slots, ATE override inputs, RX equalization override inputs, RX phase-2 calibration, TX/RX termination controls, and extra RX/TX override outputs.
- FSM macros cover override control, memory-address monitor, status monitor, fast RX startup/adaptation/calibration state bits, fast TX common-mode/RX-detect state bits, common calibration MPLL/RCAL status, continuous calibration/adaptation bits, flags, CR lock, TX DCC flags/status, OCLA observation controls, TX EQ update flag, and RX IQ phase offset.
- IRQ macros cover individual interrupt status and clear registers for RX reset/request/rate/pstate/adaptation/phase-2-calibration events, lane transceiver-mode and loopback events, DCC on-demand, TX reset/request events, and aggregate `IRQ_MASK`/`IRQ_MASK_2` enable bits.
- PMA macros cover lane/supervisor override inputs and outputs, supervisor PMA input status, TX/RX PMA input/output handoff, lane retune control, MPHY override input/output state, and RX adaptation override outputs.
- TX/RX control and PCS ATE groups mirror the RAWLANE0 tail: TX FSM timing and RX-detect permission fields, TX clock selection, DCC/continuous-status enables, OCLA/UPCS OCLA gates, RX FSM/rate-change/LOS/data-enable controls, RX OFFCAN/ADAPT continuous status, ATE RX/TX override inputs, MPLL loop bits, and RX/TX override output fields.

RAWLANE3 coverage is only the beginning of the next repeated lane pattern:

- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` is complete in this chunk and defines TX pstate, LPD, width, rate, MPLLB select, MPLL enable, override enable, master MPLL A/B state, master MPLL override enable, and async TX enable override value/enable bits.
- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1` is partial. The chunk includes all visible shift definitions and masks through `DETRX_REQ_OVRD_VAL_MASK`, but masks for later fields continue after line 43872.

## Control Flow

There is no software control flow in the chunk. Runtime control flow is supplied by driver code that includes this header and uses the macros in register read, write, and read-modify-write sequences.

The implied usage pattern is:

1. Select the matching DPCS 3.1.4 register address from the companion offset/address header.
2. Use the `__SHIFT` macro to position a field value and `_MASK` to isolate or preserve that field.
3. Combine these constants with AMDGPU register helper APIs, usually field-setting or field-getting helpers.
4. Apply the correct RAWLANE instance and register group during link/PHY bring-up, calibration, interrupt handling, diagnostics, or low-power transitions.

The visible hardware programming flow is lane repeated rather than algorithmic. RAWLANE1 and RAWLANE2 each progress from PCS interface/override definitions into FSM status/control, IRQ status/clear/mask, PMA handoff/override, TX/RX control, and ATE override/test hooks. RAWLANE0 and RAWLANE3 are partial because of chunk boundaries.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with constants.

When consumed by driver code, the fields represent mutable or observable hardware state, including:

- PCS TX/RX lane state: reset/request, pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL state, detect-RX request, TX/RX data enable, async TX enable/data, serial or parallel loopback, RX valid, and receiver adaptation signals.
- ATE and override state: per-field override values and override enables for rate, width, pstate, LPD, LOS LFPS, LOS threshold, VCO/ref load values, TX beacon, VBOOST, IBOOST level, DETRX request, and loopback/data controls.
- FSM state: fast calibration/adaptation status bits, startup and power-up milestones, continuous calibration/adaptation state, CR lock state, common calibration status, TX DCC state, and observation controls.
- IRQ state: per-event interrupt status bits, clear bits, and masks for RX/TX control events, adaptation requests/disables, phase-2 calibration, lane mode, loopback, and DCC on-demand signaling.
- PMA state: lane and supervisor override values/enables, PMA input/output handoff signals, TX/RX termination controls, retune state, MPHY state, PWM/asynchronous PMA control, and RX adaptation phase adjustment.
- TX/RX control state: FSM enable/rate-change bits, RX LOS mask counters, RX data-enable override timing/reference tracking, TX clock enable/selection, beacon wait timing, TX wait-for-MPLL-off timing, and RX-detect permissions across p-states.

Most registers are compact bitfields. Consumers must preserve unrelated bits during read-modify-write unless the hardware sequence explicitly allows a full register write. Reserved masks document occupied bit ranges but do not make those bits safe to program.

## Dependencies

This header segment depends on the rest of `dpcs_3_1_4_sh_mask.h` for include guards, file-level generated context, and the lane/register groups outside this chunk.

It also depends on companion AMD ASIC register headers for register offsets and addresses. This file gives masks and shifts only; it does not encode MMIO addresses, reset values, access modes, legal enumerated values, sequencing requirements, timing delays, polling conditions, or power-domain constraints.

Runtime consumers are AMDGPU DPCS/display PHY code and register helper macros that compose values from `_MASK` and `__SHIFT`. Meaningful call sites are expected around USB-C/DisplayPort PHY lane setup, link training, lane power management, RX/TX calibration, interrupt servicing, diagnostics, and ATE/test paths.

The chunk is generated data. The authoritative source for field legality and side effects is the hardware register database/specification plus surrounding AMDGPU driver code.

## Risks And Invariants

- Boundary incompleteness is real: line 41455 begins after the first `TX_FSM_CTL` RAWLANE0 shifts, and line 43872 stops before the rest of RAWLANE3 `TX_OVRD_IN_1` masks.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register and RAWLANE instance.
- RAWLANE1 and RAWLANE2 repeat the same broad register pattern. Mechanical edits must preserve lane-specific prefixes and must not collapse the generated identifiers across lanes.
- Similar names differ by direction and interface layer, such as PCS vs PMA, TX vs RX, `OVRD_IN` vs `OVRD_OUT`, and IRQ status vs IRQ clear. Mixing them can compile cleanly while targeting the wrong hardware bit.
- Many fields are override-enable pairs. Setting an override value without the matching enable bit, or setting the enable with a stale value, can produce misleading hardware behavior.
- IRQ status, clear, and mask registers are distinct macro groups. The header does not state whether clear bits are write-one-to-clear or have other write semantics.
- Reserved masks such as `RESERVED_15_*` identify packed ranges but do not define safe values. Consumers should not infer writability from the presence of these macros.
- Masks use `L` suffix constants. Callers should preserve unsigned 16/32-bit register semantics when shifting, complementing, or combining high-bit masks.
- Generated-header mistakes are high impact because wrong masks or shifts would not necessarily fail compilation; they would alter PHY, calibration, or interrupt behavior at runtime.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, including `TX_WAIT_MPLL_OFF_TIME`, p-state RX-detect permission shifts, and the preceding RAWLANE0 PMA groups.
- Earlier chunks are needed to determine whether RAWLANE0 has the same full PCS/FSM/IRQ/PMA pattern as RAWLANE1 and RAWLANE2.
- Next chunk is needed for the remaining masks of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, including DETRX enable, VBOOST, IBOOST, TX beacon, and reserved masks.
- Later chunks are needed for the rest of RAWLANE3 PCS/FSM/IRQ/PMA/TX/RX control pattern and any following RAWLANE or DPCS system blocks.
- Companion offset/address headers are required to map these shift/mask macros to actual registers.
- Driver call sites are required to identify actively programmed fields, diagnostic-only fields, reserved-bit preservation rules, interrupt clear semantics, and required calibration/link-training order.


### chunk_adb7fb8cb796_0019 lines 43873-46363

# Chunk Research: chunk_adb7fb8cb796_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 43873-46363

## Scope and Role

This chunk is a declarative slice of the generated AMDGPU DPCS 3.1.4 shift/mask header. It contains preprocessor constants for DPCSSYS CR2 register fields only: `__SHIFT` macros encode field bit positions and `_MASK` macros encode field masks. There are no C functions, structs, variables, executable statements, branches, loops, or direct register accesses in this range.

The range starts in the middle of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, where only the remaining mask definitions are visible, then covers many `RAWLANE3` PCS/PMA/FSM/IRQ/TX/RX control registers. It then covers repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane status/calibration/control field layouts, and begins the corresponding `RAWAONLANE3` block through the visible part of `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE`.

## Visible APIs

The API surface is the macro namespace exported to AMDGPU register programming code. Visible names follow the generated contract:

- `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`

This line range contains 2099 `#define` statements: 1046 shift macros and 1053 mask macros. The uneven count is caused by chunk boundaries that split registers across adjacent chunks.

Major visible register surfaces include:

- `RAWLANE3_DIG_PCS_XF_*`: TX/RX PCS inputs, override inputs/outputs, PCS acknowledgements, RX adaptation acknowledgements/FOM, TX cursor direction readbacks, lane number, ATE overrides, TX/RX termination controls, RX equalization overrides, phase-2 calibration, master MPLL loop control, and extra TX/RX override groups.
- `RAWLANE3_DIG_FSM_*`: override control, memory/status monitors, fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ calibration controls, TX common-mode/RX-detect/RX power-up/VCO wait/VCO calibration controls, continuous calibration/adaptation controls, fast flag/status registers, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common-calibration MPLL/RCAL status, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*`: interrupt status/clear/mask fields for RX reset, RX request, RX rate, RX P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- `RAWLANE3_DIG_PMA_XF_*`: lane/supervisor/PMA/TX/RX/MPHY override and observation fields, lane RTUNE control, and RX adaptation override output.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM controls, TX clock control, TX DCC continuous status, OCLA/UPCS OCLA readout, RX LOS/data enable override controls, and continuous offcan/adaptation status.
- `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2`: repeated always-on lane fields for AFE/DFE offsets, RX adaptation readbacks, phase adjust maps, MPLL coarse tune placeholders, power-up done, adaptation done/flags, per-tap DFE adaptation, slicer control, common-calibration status, adaptation control words, MPLL disable, TX/RX override inputs, LOS and signal-detect filter controls, stats, RX override outputs, signal-detect calibration/code, VREF generator enable, calibration codes, RX DCC calibration code banks, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware adaptation/calibration config, lane transceiver mode override/input, and RX signal-detect configuration.
- `RAWAONLANE3`: the start of the same always-on lane pattern is visible through `INIT_PWRUP_DONE`; the remaining lane-3 adaptation/readback registers continue after this chunk.

## Control Flow

There is no local control flow. The only structure is the generated ordering of comment markers followed by field macros. Runtime behavior is indirect: external AMDGPU code includes this header, combines these masks and shifts with companion register-offset macros, and uses register helper macros or MMIO accessors to compose, update, and decode hardware register words.

Implied external flows include lane reset/request/ack handshakes, TX/RX rate and width programming, RX adaptation and calibration sequencing, phase-2 calibration, FSM monitoring, interrupt masking and clearing, PMA/MPHY override programming, signal-detect filtering/calibration, DCC calibration, MPLL/common-calibration status polling, and lane transceiver mode override. This chunk provides field layout constants only; it does not encode programming order, polling loops, delay requirements, or access permissions.

## State and Data Model

The chunk owns no mutable software state. It describes hardware register state for CR2 lane control and always-on lane status blocks.

State represented by visible fields includes:

- PCS TX/RX state: reset, request, acknowledgement, P-state, low-power detect, width, rate, MPLL selection/enable/state, DETRX request/result, TX beacon, VBOOST/IBOOST, RX CDR/VCO load values, adaptation request/continuous/offcan controls, RX EQ values, termination controls, RX data enable, and loopback controls.
- ATE and override state: many `*_OVRD_VAL` and `*_OVRD_EN` field pairs allow software or test flows to force normally hardware-driven signals. These are visible across PCS, PMA, MPHY, TX/RX, signal-detect, transceiver-mode, and data-enable controls.
- FSM and monitor state: fast calibration/adaptation control bits, memory/status monitor fields, calibration done/fail/timeout flags, lock/status indicators, common-calibration MPLL/RCAL state fields, TX DCC status/flags, and OCLA capture/status fields.
- IRQ state: status bits, clear bits, and mask bits for RX/TX control events and lane calibration/mode transitions.
- Always-on analog/readback state: AFE/CTLE/DFE offsets, RX adaptation values for ATT/VGA/CTLE/DFE taps/IQ, adaptation done flags, RX phase adjust placeholders, slicer control values, signal-detect HF/LF filter/codes/output overrides, RX DCC calibration codes, VREF generator enable, and calibration-code placeholders.
- Power and clock-related state: MPLLA/MPLLB coarse-tune reserved fields, `PH2_PWRUP_DONE`, MPLL disable, MPLL bandgap control wait/delay bits, common-calibration status, TX DCC continuous enable/status, and lane transceiver mode fields.

Most masks are 16-bit-shaped constants with an `L` suffix. Many registers expose reserved high-bit masks such as `RESERVED_15_*`; those are still exported as macros but do not imply safe write semantics.

## Dependencies

- Companion DPCS 3.1.4 offset/address headers provide the register addresses for these field layouts. This `_sh_mask` slice is not useful by itself for MMIO without the matching offsets.
- AMDGPU register helper code depends on exact generated names when using `REG_GET`, `REG_SET`, `REG_UPDATE`, or related field-composition helpers.
- Numeric values depend on AMD's generated ASIC register database for DPCS 3.1.4. The header contains no reset values, access mode annotations, enumerated value meanings, side-effect descriptions, or hardware sequencing rules.
- Conceptual dependencies include DisplayPort/PHY lane training, PCS/PMA handshakes, RX equalization and adaptation, DCC and signal-detect calibration, MPLL/common calibration, interrupt clear/mask semantics, and test/ATE override paths.
- The repeated `RAWAONLANE0/1/2/3` patterns imply instance-parallel lane hardware. Consumers must pair each lane's field macros with the matching lane register offsets rather than assuming masks alone select a lane.

## Risks and Invariants

- This is hardware ABI metadata. A wrong mask or shift can silently set the wrong hardware bit, clear unrelated bits, or cause incorrect status interpretation.
- `__SHIFT` and `_MASK` pairs must stay aligned. Boundary-split registers make this especially important when validating or regenerating this file.
- Macro names are part of the driver-facing API. Renaming a macro can break consumers even if the numeric value is unchanged.
- Override fields are high risk. Setting an `*_OVRD_EN` bit can force hardware away from normal control paths; setting only an `*_OVRD_VAL` bit may have no effect without the matching enable bit.
- Status, clear, mask, control, readback, reserved, and test fields are not distinguished by C type. External code must know whether a field is read-only, write-one-to-clear, latched, timing-sensitive, or reserved.
- Reserved masks are exposed like ordinary masks. Consumers should not infer that reserved bits are safe to write.
- Lane families are highly repetitive. Copy/paste mistakes that mix `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, and `RAWAONLANE3` symbols can compile while targeting the wrong register instance.
- Calibration, adaptation, reset, request/ack, DCC, signal-detect, MPLL, and PMA/MPHY fields affect live PHY/link behavior. Incorrect programming can disrupt display link training or lane bring-up rather than causing a local software failure.

## Unresolved Cross-Chunk References

- Lines 43873-43880 are only the tail masks for `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`; the comment marker and corresponding shift macros for this register are before the requested range.
- Line 46363 includes `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE__PH2_PWRUP_DONE_MASK`, but the matching `RESERVED_15_2_MASK` appears at line 46364 outside this chunk.
- `DPCSSYS_CR2_RAWAONLANE3_DIG_RX_ADPT_ATT` and the rest of the lane-3 always-on adaptation/status/control pattern begin after this range.
- Earlier CR2 lane definitions before `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, and later CR2 lane-3 always-on definitions, are outside this chunk and must be merged by a per-file report if full-file coverage is needed.
- Register offsets, reset values, legal values, access permissions, and actual AMDGPU call sites are outside this `_sh_mask` slice.


### chunk_4d94f468c828_0020 lines 46364-48809

# Chunk Research: chunk_4d94f468c828_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 46364-48809

## Scope

This chunk is a generated ASIC register shift/mask slice for the DPCS 3.1.4 `dpcssys_cr2_rdpcstxcrind` address block. It contains C preprocessor constants only: no functions, structs, enums, storage definitions, includes, or executable statements.

The exported surface is a dense set of `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The line range contains 2,142 visible `#define` lines: 1,072 shift constants and 1,070 mask constants across 299 distinct register macro bases. The imbalance is from chunk boundaries: line 46364 is the final mask for a register that started before the chunk, while lines 48806-48808 are shifts whose matching masks are after the chunk.

Major visible macro families:

- `DPCSSYS_CR2_RAWAONLANE3_*`: tail of lane 3 always-on raw lane digital field definitions.
- `DPCSSYS_CR2_RAWAONLANEX_*`: generic/repeated always-on raw lane digital field definitions.
- `DPCSSYS_CR2_SUPX_*`: generic/repeated supervisor/common PLL, reference, bandgap, prescaler, RTUNE, and analog override/status field definitions.
- `DPCSSYS_CR2_LANEX_*`: generic/repeated lane ASIC override/status and TX power-control field definitions.

The chunk starts in the tail of `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE` and ends inside `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL`. The next register, `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, begins immediately after this range.

## APIs And Data Defined

There are no callable APIs. The API contract is compile-time availability and numeric correctness of register field constants used by AMD display/DPCS register helpers and generated register tables.

Visible register-field categories:

- RX adaptation and equalization fields for `RAWAONLANE3` and `RAWAONLANEX`: ATT/VGA/CTLE adaptation values, DFE tap values, RX slicer controls, phase adjustment, adaptation done/status placeholders, and FOM/IQ-related fields.
- Fast calibration/bring-up flags: `FAST_FLAGS` and `FAST_FLAGS_2` expose many one-bit controls for startup calibration, RX adaptation, AFE/DFE calibration, VCO wait/calibration, continuous calibration/adaptation, DCC, VPHUD/VREF, signal detect, TX RXDET, and RTUNE skip behavior.
- Calibration and status fields: common MPLL and RCAL init/done status, RX LOS masking, signal-detect filter controls, signal-detect calibration/HF/LF codes, VREF generator enable, IOFF/ICONST/VREFGEN codes, RX DCC I/Q code registers, and TX DCC bank/control fields.
- Override/ASIC observation fields: RX/TX disable overrides, RX override output groups, signal-detect output override/input, lane transceiver mode override/input, firmware adaptation/calibration config, and raw ASIC input/output mirrors.
- `SUPX` common block fields: reference clock override, MPLLA/MPLLB divided/HDMI clock overrides, MPLLA/MPLLB override inputs, SSC peak/stepsize fields, charge pump and gain-stage overrides, supervisor and prescaler overrides, level overrides, ASIC input mirrors, bandgap and analog prescaler/RTUNE controls, MPLL power-control overrides/status/timers/calibration, SSC spread type, clock/reset power-up timers, RTUNE configuration/status/set values, and analog override outputs/status.
- `LANEX` lane-level fields: lane loopback/ACJTAG override, TX ASIC override inputs and outputs, RX ASIC override inputs/outputs, RX equalization and CDR/VCO ASIC inputs, OCLA enable bits, TX power-state programming for P0/P0S/P1/P2, TX power-up timing, TX DCC CR-bank/DAC access, TX clock alignment, and the beginning of TX LBERT control.
- Some register comments have no field macros in this window, such as `DPCSSYS_CR2_SUPX_DIG_IDCODE_LO`, `DPCSSYS_CR2_SUPX_DIG_IDCODE_HI`, `DPCSSYS_CR2_RAWAONLANE3_DIG_FW_MM_CONFIG`, and `DPCSSYS_CR2_RAWAONLANEX_DIG_TX_DCC_CONFIG`. They are generated register markers without visible field definitions in this chunk.

Most masks are 16-bit `L`-suffixed values, reflecting the apparent 16-bit indexed register field width in this DPCS block. A few fields consume the full register payload with `0xFFFFL`; many others are narrow status/control bits with paired reserved masks.

## Control Flow

There is no runtime control flow in this source range. Source order is the only structure:

1. Tail of `RAWAONLANE3` always-on lane digital fields.
2. Complete visible `RAWAONLANEX` generic always-on lane digital field pattern.
3. `SUPX` supervisor/common PLL and analog support fields.
4. `LANEX` generic lane ASIC override/status fields and the start of TX power-control fields.

The implied consuming flow is outside this header:

1. A DPCS 3.1.4 source includes this shift/mask header with the matching offset/header files.
2. Register helper macros token-paste register and field names to locate the `__SHIFT` and `_MASK` constants.
3. Read/modify/write helpers clear the field using `_MASK`, shift the input value using `__SHIFT`, and write the resulting value to the DPCS indexed register address.
4. Hardware state changes in RX/TX lane adaptation, calibration, PLL, supervisor, RTUNE, power, test, or override logic.

## State And Data Effects

The chunk has no software state and performs no direct reads or writes. It describes hardware state that other driver code may read or program.

Important hardware state represented here includes:

- RX adaptation state: attenuation, VGA, CTLE boost/pole, DFE taps 1-5, slicer controls, IQ/phase-related fields, and adaptation control words.
- Calibration state: MPLL/RCAL init/done flags, signal-detect calibration values, RX DCC calibration codes, TX DCC bank/DAC access, VREF/IOFF/ICONST values, and RTUNE set/status values.
- Bring-up shortcuts and bypasses: `FAST_*` flags can skip or accelerate RX/TX calibration, VCO waits, continuous calibration, signal-detect calibration, and TX RTUNE behavior.
- Override state: many `*_OVRD_IN`, `*_OVRD_OUT`, and `*_ASIC_IN` fields expose override enable/value pairs or hardware-observed mirrors for clocks, resets, PLL parameters, lane modes, RX/TX analog controls, signal-detect behavior, and power sequencing.
- Common PLL/supervisor state: reference clock selection, MPLLA/MPLLB controls, SSC peak/stepsize, charge pump parameters, supervisor level/prescaler controls, bandgap controls, MPLL power-control status/timers/calibration, and analog override outputs.
- Lane power/test state: TX P-state enables/resets/data/RXDET/VBOOST/DCC-comp calibration, TX power-up timers, clock alignment FIFO controls, OCLA observation enable, and LBERT mode/error/pattern fields.

Several fields look status-like or handshake-like by name, including `*_DONE`, `*_INIT`, `*_STAT`, `*_ACK`, `*_IN`, and `*_ASIC_IN`. Several fields look write-control or clear/trigger-like by name, including override enables, resets, `REQ`, `CTRL_UPD`, `RANGE_UPD`, and `TRIGGER_ERR`. The header does not encode access type, reset value, polling requirements, or side effects.

## Dependencies And Integration

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. It provides addresses such as `ixDPCSSYS_CR2_RAWAONLANE3_DIG_RX_ADPT_ATT` at `0x4317`, `ixDPCSSYS_CR2_RAWAONLANEX_DIG_AFE_ATT_IDAC_OFST` at `0x7000`, `ixDPCSSYS_CR2_SUPX_DIG_IDCODE_LO` at `0x8000`, and `ixDPCSSYS_CR2_LANEX_DIG_ASIC_LANE_OVRD_IN` at `0x9000`.
- This header is protected by `_dpcs_3_1_4_SH_MASK_HEADER`; the include guard and license are outside this chunk.
- Consumers depend on AMD register access helpers that combine register offsets with these masks and shifts, commonly through generated register-list structures and `REG_GET`/`REG_SET`/`REG_UPDATE`-style macros.
- The visible `CR2` register names are part of a larger repeated DPCS pattern. Earlier CR0/CR1 blocks and later display-decoder/DCIO blocks are outside this chunk.
- Correct semantics depend on the hardware register database that generated this file. This chunk exposes field positions and masks, but not reset values, legal value ranges, access permissions, timing, or hardware sequencing constraints.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any wrong shift or mask can silently program the wrong hardware bits while still compiling.
- Shift/mask pairs must remain synchronized by exact base name. The chunk-local pair check is intentionally incomplete at both boundaries: line 46364 has a mask without its shift, and lines 48806-48808 have shifts without their masks.
- Reserved masks are part of the generated contract. Consumers should not infer that reserved bits are safe to write merely because masks are present.
- The `RAWAONLANE3` and `RAWAONLANEX` blocks are similar but not identical in naming scope. Human edits could accidentally mix instance-specific lane 3 macros with generic lane-X macros.
- The `SUPX` MPLLA/MPLLB blocks are heavily mirrored. Copy/generator drift between A and B PLL definitions would create topology- or clock-source-specific failures.
- Many override registers pair value bits with enable bits. Setting a value mask without the matching enable mask, or vice versa, can leave hardware under firmware/default control or unexpectedly force analog state.
- Status/handshake fields such as calibration done, power-control status, DAC ACK, ASIC input mirrors, and override outputs should be treated as observations unless the consuming register spec says otherwise.
- Power, reset, clock, VCO, DCC, VREF, and RTUNE controls can affect physical link stability. Incorrect use downstream may cause link training failures, blank displays, intermittent signal detect, or power sequencing faults.
- `TX_PWRCTL_TX_PSTATE_*` fields encode repeated P-state behavior, but P2 adds `TX_P2_ALLOW_VBOOST` and shifts the DCC-comp calibration field compared with P0/P0S/P1. Consumers must not blindly reuse a P0/P1 mask layout for P2.
- The line range cuts off inside `TX_LBERT_CTL`, so local validation cannot prove that register's full mask set from this chunk alone.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE__RESERVED_15_2__SHIFT` is before line 46364; this chunk only contains its `_MASK`.
- Earlier `RAWAONLANE3` fields, including AFE/DFE offset, RX IQ/FOM, phase, MPLLA/MPLLB coarse tune, and the start of `INIT_PWRUP_DONE`, are in the previous chunk.
- `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL__TRIGGER_ERR_MASK`, `__PAT0_MASK`, and `__RESERVED_15_15_MASK` are after line 48809.
- The following RX power-control register family starts at `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0` after this chunk and is needed to complete the generic lane TX/RX power-control picture.
- Actual call sites, register helper implementations, legal field values, and hardware side effects are outside this generated shift/mask chunk.


### chunk_81b97d507c4f_0021 lines 48810-51250

# Chunk Research: chunk_81b97d507c4f_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 48810-51250

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 shift/mask header for AMD display hardware. It contains C preprocessor constants only: register comments followed by `__SHIFT` and `_MASK` macros for bitfields. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the previous `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL` register group, carrying only the trailing `TRIGGER_ERR`, `PAT0`, and reserved masks. It then covers a large CR2 lane register area for RX power sequencing, VCO calibration, CDR, RX adaptation, statistics, analog overrides/status, RAWLANE PCS/PMA cross-fabric control, FSM flags, interrupts, TX/RX control, and ATE overrides. Near line 51050 it changes address block to `dpcssys_dcio_dcio_dispdec`, covering global DCIO/UNIPHY link and reset fields. It ends at the first shift macro of the next address block, `dpcssys_dcio_dcio_chip_dispdec`, leaving `DC_GPIO_GENERIC_MASK` incomplete.

## APIs And Data Defined

- Public API surface is 2,146 visible `#define` constants: 1,072 `__SHIFT` macros and 1,074 `_MASK` macros.
- Macros follow the generated field naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Most CR2 lane definitions are 16-bit register fields with masks ending in `L`, such as `0x0001L`, `0xF800L`, or `0xFFFFL`.
- The DCIO/UNIPHY portion uses 32-bit masks for display controller and PHY routing registers, such as `0x03000000L`, `0xFF000000L`, and reset bits through `0x00020000L`.
- This header supplies bit positions and masks only. Register offsets are in the matching `dpcs_3_1_4_offset.h`, for example `ixDPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `regUNIPHYA_CHANNEL_XBAR_CNTL`.

Major visible register families include:

- RX power-state and power-up timing: `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration and status: `RX_VCO_CAL_CTRL_0` through `CTRL_2`, `RX_VCO_CAL_TIME_0/1`, and `RX_VCO_STAT_0` through `STAT_2`.
- RX alignment, LBERT, CDR, and DPLL fields: XAUI comma mask, LBERT control/error, CDR controls/status, and DPLL frequency bounds.
- RX adaptation and statistics: `ADPT_CFG_0` through `ADPT_CFG_9`, reset/status fields for ATT/VGA/CTLE/DFE taps, DFE/slicer offsets, CR bank address/data, statistical match controls, statistic counters 0-6, sample counts, and stop controls.
- MPHY and analog lane overrides/status: TX/RX analog override outputs, termination-code overrides, TX equalization controls, RX power/VCO/calibration/DAC/AFE/scope/slicer controls, analog status registers, signal-detect overrides, and TX DCC DAC overrides.
- Low-level raw lane PCS/PMA cross-fabric registers: TX/RX override inputs and outputs, PCS input/output mirrors, RX adaptation acknowledgement/FOM, TX pre/main/post direction fields, lane number, ATE overrides, PMA TX/RX request/reset/data-enable/loopback overrides, RTUNE, and MPHY/PMA override bridges.
- Lane FSM and interrupt controls: FSM override/jump/status registers, fast-calibration/adaptation flags, common calibration status, CR locks, TX DCC status, IRQ latch/clear/mask registers, lane transceiver-mode IRQs, PH2 calibration IRQs, loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs.
- Global DCIO and UNIPHY controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHYA/B/C_LINK_CNTL`, channel crossbars for UNIPHYA through UNIPHYE, `DCIO_WRCMD_DELAY`, pin straps, intercept state, backlight PWM frame-start selection, GSL/genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.

## Control Flow

There is no runtime control flow in this chunk. The constants affect execution indirectly through code that includes this header and uses token-pasting register-field macros to assemble read/modify/write operations.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes `dpcs/dpcs_3_1_4_sh_mask.h` together with related generated register headers.
2. Register table macros pair `reg*` or `ix*` offsets from `dpcs_3_1_4_offset.h` with field masks and shifts from this header.
3. Register helpers use the `*_MASK` value to preserve unrelated bits and the `__SHIFT` value to position a field value before MMIO writes or after MMIO reads.
4. Hardware-side state machines then interpret the programmed fields for lane power sequencing, calibration, interrupt handling, PHY routing, and resets.

Because this is a generated macro API, control-flow risk comes from consumers silently programming the wrong hardware field if a mask or shift is wrong, not from branches in this file.

## State And Data Effects

- The chunk has no mutable software state and performs no I/O itself.
- Consumers use these constants to modify hardware register state for DPCS CR2 lanes, RAWLANE PCS/PMA bridges, lane FSMs, IRQ routing, DCIO clocks, UNIPHY channel routing, and soft resets.
- RX power and timing fields control analog AFE, voltage regulator clocking, deserializer/CDR enables, VCO reset/calibration, continuous calibration, digital clock enables, and fast-start timing.
- VCO/CDR/DPLL fields expose calibration knobs, status bits, frequency tune/count values, phase/frequency update gains, and frequency bounds.
- Adaptation/statistics fields expose lane equalization and measurement state: ATT/VGA/CTLE/DFE control/status, slicer levels, statistical match patterns, sample counts, and statistic counters.
- Analog override fields can bypass normal lane FSM ownership by forcing TX/RX analog enables, resets, data rate, termination, equalization, signal detect, DCC DAC controls, loopback, and PWM/MPHY state.
- RAWLANE PCS/PMA override fields bridge software, PCS, PMA, ATE, and FSM ownership of lane reset/request, P-state, low-power disable, rate, width, MPLL state, data enables, loopback, VBOOST/IBOOST, RX valid, and term/equalization controls.
- DCIO/UNIPHY fields affect global display I/O state, including channel inversion, channel crossbar source selection, pinstrap interpretation, intercept state visibility, GSL/genlock/swaplock pad routing, and soft reset bits for UNIPHY, DSYNC, and power sequencer blocks.

## Dependencies

- Direct include dependency found in this repository: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this header.
- Matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; this chunk's field macros are not useful for MMIO access without those `reg*` and `ix*` addresses.
- Field access depends on AMD display register macros that paste register and field tokens, including local conventions such as `*_SF`, `LE_SF`, `REG_FIELD_VALUE`, `REG_SET`, `REG_UPDATE`, or related display-core helpers.
- Neighbor ASIC headers such as `dpcs_4_2_0_sh_mask.h`, `dcn_4_1_0_sh_mask.h`, and older DCE/DCN headers contain similar field names but different generated placement and sometimes wider masks. They are references for pattern comparison, not substitutes for this ASIC contract.
- The semantics of reserved fields, field reset values, and legal enumerations are not present here; they depend on the hardware register database and display driver programming sequences.

## Risks And Invariants

- Generated-register fidelity is the key invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can corrupt adjacent hardware fields during read/modify/write operations.
- `__SHIFT` and `_MASK` definitions must stay paired by exact token names. Token-pasting users depend on spelling and suffix conventions, not just numeric values.
- Reserved masks are part of the generated contract. Consumers must not infer that reserved bits are safe to write just because this file names their masks.
- The chunk starts mid-register at `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL`, so local analysis will see mask macros without corresponding shift macros in this range.
- The chunk ends after `DC_GPIO_GENERIC_MASK__DC_GPIO_GENERICA_MASK__SHIFT`, so local analysis will see a shift macro without its matching mask or sibling fields.
- Several control groups expose override enable/value pairs. Incorrectly setting an override enable while leaving a stale override value can force lane reset, request, rate, data-enable, calibration, loopback, or termination behavior away from normal FSM ownership.
- IRQ latch, clear, and mask registers use near-identical names. Mixing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields can create missed interrupts or uncleared pending state.
- Similar UNIPHY channel crossbar groups repeat across A/B/C/D/E. Copying a mask from one group to another may compile but route the wrong PHY/channel if the offset side is mismatched.
- Some registers define only reserved or no-connect fields in this range. Automated validation should not treat low information density as dead code; these are still part of the generated address map.

## Unresolved Cross-Chunk References

- Lines immediately before 48810 contain the `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL` comment and its `MODE`, `TRIGGER_ERR`, `PAT0`, and reserved shift definitions plus `MODE_MASK`.
- Lines after 51250 contain the rest of `DC_GPIO_GENERIC_MASK` and the remaining `dpcssys_dcio_dcio_chip_dispdec` address block.
- Register offsets, base indexes, and indirect-indexing details are outside this chunk in `dpcs_3_1_4_offset.h`.
- Actual programming sequences for these fields are outside this header, primarily in DCN 3.1.4 resource/link-encoder/PHY setup code and shared AMD display register helper code.
- Hardware reset values, access types, side effects, and legal enumerations are not present in the generated shift/mask header and must be resolved from the register database or from consuming driver code.


### chunk_33ed89a96f72_0022 lines 51251-53620

# Chunk Research: chunk_33ed89a96f72_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 51251-53620

## Scope

This chunk is a generated AMD DPCS 3.1.4 register field mask/shift header segment. It contains preprocessor constants only: `#define` entries for register field `__SHIFT` values and matching `_MASK` bit masks. There are no C functions, structs, enums, runtime branches, or direct register accesses in the chunk.

The first visible lines continue a `DC_GPIO_GENERIC_MASK` register definition that began before line 51251. The final visible line starts `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` and only exposes the first shift define, so that register definition continues after line 53620.

## API Surface

The exported API is the macro naming convention used by AMD display code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value.

Major visible register families:

- `DC_GPIO_GENERIC_*`: generic GPIO A-G mask, output/input value, enable, and receive/pull-down/strength fields.
- `DC_GPIO_DDC{1..5}_*` plus `DC_GPIO_DDCVGA_*`: DDC clock/data mask, pad power-down, receive, AUX pad mode/polarity, hardware pull-down enable, strength, A/EN/Y fields.
- `DC_GPIO_GENLK_*`: genlock clock, vsync, and swaplock A/B mask, A/EN/Y fields.
- `DC_GPIO_HPD_*`: HPD1-HPD6 mask, A/Y fields, enable fields, schmitt/slew/spare/select fields.
- `DC_GPIO_PWRSEQ{0,1}_EN`, `DC_GPIO_PAD_STRENGTH_{1,2}`, `PHY_AUX_CNTL`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_{0..5}`, and `AUXI2C_PAD_ALL_PWR_OK`: pad routing, RX/pull-up enables, AUX termination/swaps/tuning/I2C controls, and PHY power-ok status.
- `RDPCSTX0_*`: full register field set for the first RDPCS transmitter block in `addressBlock: dpcssys_dpcs0_rdpcstx0_dispdec`.
- `DPCSSYS_CR0_*`: CR address/data fields for the DPCS system CR block.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED{0..57}`: reserved macro control registers, each represented as a whole-register reserved field.
- `RDPCSTX1_*`: matching field set for the second RDPCS transmitter block in `addressBlock: dpcssys_dpcs0_rdpcstx1_dispdec`, ending mid-definition at `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD`.

The `RDPCSTX0_*` and `RDPCSTX1_*` blocks expose nearly parallel register APIs for two transmitter instances. They include control, clock, interrupt, PLL update data, CR address/data, SRAM control, scratch/spare, PHY control 0-17, fuse fields, RX load values, DMCU DPALT reserved controls, DPALT driver access control, lane byte order control, and PLL update override fields.

## Control Flow

There is no executable control flow in this chunk. Any control semantics are encoded in field names for downstream driver code to use when composing register values. Examples include:

- Reset and enable sequencing fields such as `RDPCS_CBUS_SOFT_RESET`, `RDPCS_SRAM_SOFT_RESET`, `RDPCS_TX_SOFT_RESET`, `RDPCS_TX_FIFO_EN`, and `RDPCS_TX_FIFO_START`.
- Handshake/status fields such as `RDPCS_TX_PLL_UPDATE_REQ`, `RDPCS_TX_PLL_UPDATE_PENDING`, `RDPCS_PHY_RTUNE_REQ`, `RDPCS_PHY_RTUNE_ACK`, `RDPCS_PHY_DP_TXn_REQ`, `RDPCS_PHY_DP_TXn_ACK`, and clock-on/status fields.
- Interrupt event, clear, and mask fields in `RDPCSTX{0,1}_RDPCSTX_INTERRUPT_CONTROL`.
- DPALT access/blocking fields such as `RDPCS_DMCU_DPALT_DIS_BLOCK_REG`, `RDPCS_ALLOW_DRIVER_ACCESS`, and `RDPCS_DRIVER_ACCESS_BLOCKED`.

The implied runtime flow belongs to callers: select a register instance, clear/set masked fields using these constants, then perform MMIO reads/writes through AMDGPU/DC register helper layers outside this header.

## State Model

The chunk models hardware register state as 32-bit bitfields. It defines bit positions and masks for:

- GPIO state: generic, DDC, VGA DDC, genlock, swaplock, HPD, backlight/power sequence, RX enable, pull-up enable, pad strength, and AUX/I2C electrical tuning.
- AUX/DDC pad state: pad mode, polarity, RX selection, termination enable, lane polarity swap, hysteresis, voltage output tuning, I2C mode, and 1.2V enable bits.
- RDPCS transmitter state: resets, FIFO lane enables, lane bit/byte order, clock gates/enables/status, interrupt events and masks, PLL update fields, CR mailbox address/data, SRAM power state, scratch/spare state, and PHY power/reset/status.
- PHY lane state: per-lane TX reset/disable/clock-ready/data-enable/request/ack, voltage swing/equalization/training controls, loopback controls, lane rates/widths, detect-RX request/result, MPLLB fractional/SSC/divider/calibration controls, fuses, DCO tuning, RX load values, and generic in/out buses.
- DPALT state: reserved DMCU DPALT mirror/control fields and driver access gating.

The state definitions are declarative. They do not specify reset defaults, access permissions, read/write side effects, polling requirements, or ordering constraints.

## Dependencies

Direct dependencies in the chunk are minimal:

- The macros depend on the encompassing header guard and preceding/following generated content in `dpcs_3_1_4_sh_mask.h`.
- They are intended to pair with register address macros from the corresponding `dpcs_3_1_4_offset.h` or related ASIC register headers, though those addresses are not visible in this chunk.
- Runtime use depends on AMDGPU/DC register helper macros and MMIO accessors that combine address, mask, and shift constants.
- Field names mirror hardware register specifications for DPCS, DCIO UNIPHY, GPIO, AUX/DDC, HPD, and RDPCS transmitter blocks.

There are no includes, type references, function calls, or data dependencies inside the visible lines.

## Risks

- This is generated hardware interface data; hand edits can silently break register programming if a mask, shift, instance prefix, or reserved field name diverges from the hardware spec.
- Several fields have semantically active names despite being only constants, including reset, clock gate, interrupt clear, power, and DPALT access bits. Misuse by callers can leave PHY lanes, FIFOs, or AUX/DDC pads in invalid states.
- Repeated `RDPCSTX0_*` and `RDPCSTX1_*` definitions are structurally similar. Copy/paste or generation drift between instances would be hard to catch by ordinary compilation if names remain valid but bit positions differ incorrectly.
- Field names ending in `_MASK` appear both as field names and as generated mask suffixes, producing identifiers such as `...__RDPCS_REG_FIFO_ERROR_MASK_MASK`. Consumers must distinguish the hardware field named `*_MASK` from the generated `_MASK` macro suffix.
- The chunk provides no reset values, access mode metadata, volatility semantics, or documentation of read-to-clear/write-one-to-clear behavior. Callers must rely on higher-level driver knowledge and hardware documentation.
- The line range begins and ends mid-register-definition, so a chunk-only reader cannot fully validate boundary register completeness.

## Unresolved Cross-Chunk References

- `DC_GPIO_GENERIC_MASK` starts before this chunk. Line 51251 begins at `DC_GPIO_GENERICA_PD_DIS__SHIFT`, so the preceding chunk likely contains the register comment and `DC_GPIO_GENERICA_MASK__SHIFT`.
- Register address definitions for all visible register names are outside this `_sh_mask.h` chunk, likely in generated offset headers.
- Downstream consumers that apply these masks and shifts are outside this header and must be consulted to understand actual programming order, locking, polling, and side effects.
- The `addressBlock: dpcssys_dcio_dcio_uniphy0_dispdec` marker is visible, but this chunk does not show any `UNIPHY0` reserved macro control definitions before the subsequent `RDPCSTX0` block.
- The `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0..57` whole-register reserved block has no semantic detail in this chunk beyond the field width.
- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` begins at line 53619, but its mask and any following `RDPCSTX1_RDPCS_TX_PLL_UPDATE_DATA_OVRRD` definitions continue after line 53620.


### chunk_9387908ccd9e_0023 lines 53621-55194

# Chunk Research: chunk_9387908ccd9e_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 53621-55194

## Scope

This chunk is the final chunk of a generated AMD DPCS 3.1.4 register shift/mask header. It contains preprocessor constants only: every usable API surface is a `#define` naming a hardware register field shift or mask. There are no functions, structs, enums, inline helpers, or executable C control flow in this range.

The range starts in the middle of the `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` definitions, then covers complete address blocks for CR1, RDPCSPIPE0/1 DPALT PHY control, DCIO UNIPHY2/3/4 reserved macro control arrays, RDPCSTX2 transmitter and PHY controls, CR2, PWRSEQ0, and PWRSEQ1. The file ends in this chunk with the closing `#endif`.

## APIs And Exported Macros

The exported interface is a set of globally visible preprocessor symbols consumed by AMDGPU display code and register helper macros. The naming convention is:

- `<register>__<field>__SHIFT` for the bit position.
- `<register>__<field>_MASK` for the bit mask.

Major exported groups visible in this chunk:

- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` and `RDPCSTX1_RDPCS_TX_PLL_UPDATE_DATA_OVRRD`: PLL update override address/data field constants. The chunk contains the trailing address mask and the full data override pair.
- `DPCSSYS_CR1_DPCSSYS_CR_ADDR` and `DPCSSYS_CR1_DPCSSYS_CR_DATA`: 16-bit CR bus address/data fields for CR1.
- `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6`: pipe-level DPALT control/status bits for DP4 mode, DPALT disable, and DPALT disable acknowledge.
- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED57`, with equivalent `DCIO_UNIPHY3...` and `DCIO_UNIPHY4...` series: full 32-bit reserved macro-control fields.
- `RDPCSTX2_*`: a large transmitter block covering top-level TX control, clocks, interrupts, PLL/CR access, SRAM power, scratch/spare registers, PHY control registers 0-17, PHY fuse registers 0-3, RX load values, DMCU DPALT controls, driver-access gating, byte-order changes, and PLL update overrides.
- `DPCSSYS_CR2_DPCSSYS_CR_ADDR` and `DPCSSYS_CR2_DPCSSYS_CR_DATA`: 16-bit CR bus address/data fields for CR2.
- `PWRSEQ0_*` and `PWRSEQ1_*`: duplicated panel power-sequencer and backlight PWM register field constants.

The chunk contributes 1,291 `#define` lines. Most registers define exact shift/mask pairs; a few single full-register fields, such as scratch, spare, reserved macro-control, and PLL update data override, expose a `0xFFFFFFFFL` mask.

## Register Block Structure

`dpcssys_dpcssys_cr1_dispdec` maps CR1 register access. `DPCSSYS_CR1_DPCSSYS_CR_ADDR` and `DPCSSYS_CR1_DPCSSYS_CR_DATA` both expose 16-bit fields at shift 0, suggesting indirect CR register addressing/data write or read paths.

`dpcssys_dpcs0_rdpcspipe0_dispdec` and `dpcssys_dpcs0_rdpcspipe1_dispdec` expose only `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6`. The visible fields are all DP alternate-mode related: 4-lane mode selection, disable request, and disable acknowledge.

`dpcssys_dcio_dcio_uniphy2_dispdec`, `...uniphy3...`, and `...uniphy4...` are arrays of reserved UNIPHY macro-control registers. Every reserved register in this chunk has `UNIPHY_MACRO_CNTL_RESERVED` at shift 0 with mask `0xFFFFFFFFL`.

`dpcssys_dpcs0_rdpcstx2_dispdec` is the largest block in the chunk. It defines:

- TX resets, FIFO/lane enablement, lane bit order, packing mode, register-block enablement, DPALT status, PLL update request/pending, and TX soft reset in `RDPCSTX2_RDPCSTX_CNTL`.
- Reference, TX lane, SRAM, and OCLA clock controls and clock-on status bits in `RDPCSTX2_RDPCSTX_CLOCK_CNTL`.
- FIFO overflow, DPALT toggles, lane FIFO errors, clear bits, interrupt mask bits, and FIFO-disabled status/mask bits in `RDPCSTX2_RDPCSTX_INTERRUPT_CONTROL`.
- CR address/data and PLL update data registers used for indirect access or PHY/PLL programming.
- SRAM power gating state and force controls in `RDPCSTX2_RDPCS_TX_SRAM_CNTL`.
- A broad PHY register set covering reset/test powerdown, HDMI mode, reference ranges, tuning request/ack, coefficient selection, PHY lanes, MPLL/refclock controls, data enables, disable/request/ack handshakes, power states, current/voltage/equalization trims, fuse-derived EQ and PLL tuning fields, and generic in/out buses.
- DMCU DPALT shadow or reserved controls for per-lane reset/disable/clock-ready/data-enable/request/ack and P-state/MPLL/ref-clock fields.
- Driver access arbitration via `RDPCSTX2_RDPCSTX_DPALT_CONTROL_REG`.
- Per-lane byte-order transform fields in `RDPCSTX2_RDPCS_CNTL3`.

`dpcssys_pwrseq0_dispdec_pwrseq_dispdec` and `dpcssys_pwrseq1_dispdec_pwrseq_dispdec` are nearly identical. Each defines GPIO enable/control/mask/A-Y fields for `VARY_BL`, `DIGON`, and `BLON`; panel power sequence enable/target/override/polarity/state/delay fields; reference dividers; PWM active count, period, fractional enable, enable status, update delay, override bits; group lock and update-at-frame-start bits; and a 32-bit spare register.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is data-driven through ordering:

1. Address-block comments group related hardware registers.
2. Each register comment is followed by its field shifts.
3. Corresponding masks for the same fields follow the shifts.
4. Later driver code can combine a field value with the shift and mask constants to construct read-modify-write operations.

The chunk ends the whole header with `#endif`, so preprocessing of the include guard or conditional wrapper opened in an earlier chunk terminates here.

## State Model

The state represented here is external hardware state, not C memory state. Important state categories visible in field names include:

- Reset and power state: `RDPCS_CBUS_SOFT_RESET`, `RDPCS_SRAM_SOFT_RESET`, `RDPCS_TX_SOFT_RESET`, PHY resets, SRAM memory power disable/force/state, PHY power states, MPLL enable, and panel power-sequence target/state/done fields.
- Clock state: external refclk, TX lane clocks, aggregate TX clock, SRAM clock, OCLA clock, PHY ref alternate clock, clock gate disables, and clock-on indicators.
- Lane state: per-lane TX FIFO enablement, packing order, bit/byte order changes, DP lane resets/disables/data enables, request/ack handshakes, EQ/fuse trim fields, and generic PHY buses.
- Interrupt state: FIFO overflow/error status, DPALT toggle status, clear bits, mask bits, and FIFO disabled status.
- Panel/backlight state: panel sync/DIGON/BLON states and overrides, delay counters, PWM active/period counts, fractional enable, frame-start update synchronization, and group-lock pending/readback controls.
- Access arbitration state: DPALT driver access allow/block fields and DMCU DPALT block/force clock-disable fields.

Because these are macros, the header itself does not enforce legal state transitions. Sequencing constraints are implied by hardware field names and must be enforced by consumers.

## Dependencies

Visible dependencies are preprocessor-level only:

- Consumers must include this header to obtain field masks and shifts for DPCS 3.1.4 registers.
- Consumers also need register address definitions from companion ASIC register offset headers; this chunk provides field layout, not register addresses.
- Field names are tied to AMD display hardware naming and are likely consumed by AMDGPU/DC register access helper macros such as field setters/getters in other files.
- The closing `#endif` depends on an include guard or conditional opened before this chunk.

No local C declarations in this range depend on other declarations from the same chunk. The only relationships are naming consistency between shifts and masks for the same register field.

## Risks And Sharp Edges

- Generated-header drift is the main risk. Any typo in a mask, shift, register prefix, or field suffix becomes a silent hardware programming bug because the C compiler cannot validate register semantics.
- The first line of the chunk is only the mask for `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD`; its matching shift is outside this chunk. Merged research must avoid treating that register as fully introduced here.
- Several fields intentionally contain duplicated words such as `_MASK_MASK` for fields whose hardware name ends in `MASK`. This is syntactically expected in generated AMD headers but can confuse ad hoc parsers.
- Reserved UNIPHY registers expose full 32-bit masks. Downstream writes to reserved fields are risky unless hardware programming guides explicitly require them.
- `RDPCSTX2` and `PWRSEQ0/1` fields control resets, clocks, lane enablement, PLL updates, panel power, and backlight PWM. Incorrect use can cause link training failures, display blanking, panel timing violations, or power-management bugs.
- `PWRSEQ0` and `PWRSEQ1` are structurally duplicated. Copy/paste or generated-name errors can accidentally target the wrong sequencer instance while still compiling.
- The final `#endif` means any chunk merge or extraction that drops this tail can leave the header unterminated.

## Unresolved Cross-Chunk References

- The opening include guard and any file-level comments, license, generation metadata, and companion include context are before this chunk.
- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD__RDPCS_PLL_UPDATE_ADDR_OVRRD__SHIFT` is expected immediately before line 53621 but is outside this range.
- Earlier chunks likely define `RDPCSTX0`, `RDPCSTX1`, other pipe/UNIPHY/PWRSEQ instances, and the start of the DPCS address-block sequence. This chunk only shows the tail instances and should be merged with earlier chunks to understand all replicated blocks.
- The companion address header that maps these register names to offsets is not visible here.
- Runtime consumers that use these macros are outside this header; the actual sequencing for clock enable, reset release, PLL update, DPALT handshakes, panel power, and PWM programming must be researched in driver source files that include this mask header.

