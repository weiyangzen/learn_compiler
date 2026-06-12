# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_19ae89827a4a_0001: lines 1-4470
- chunk_4577f770cf89_0002: lines 4471-9120
- chunk_48d5ad7b4edc_0003: lines 9121-11899

## Synthesized Findings

### chunk_19ae89827a4a_0001 lines 1-4470

# Chunk Research: chunk_19ae89827a4a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 1-4470

## Scope

This chunk is the opening slice of the generated AMD GMC 6.0 register field mask header. It contains the license comment, the start of the include guard `GMC_6_0_SH_MASK_H`, and 4,446 visible `#define` entries. There are no C functions, structs, enums, inline helpers, executable statements, or local variables.

The macros follow the AMD register-header convention: `REGISTER__FIELD_MASK` gives a packed bit mask and `REGISTER__FIELD__SHIFT` gives the low bit position. Most values are 32-bit hexadecimal constants with an `L` suffix. Consumers combine these field constants with matching register address/index constants from `gmc_6_0_d.h` and common AMDGPU register helpers.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for these GMC 6.0 hardware areas:

- Address Translation Cache and ATS fields, including `ATC_ATS_CNTL`, ATS debug/default page/fault status/control registers, L1 read/write TLB controls and status, L2 translation request controls, ATC clock-gating fields, aperture ranges, and per-VMID PASID mapping/update-status fields.
- GMCON control fields for GMC debug/stall/clear state, stutter and self-refresh control, deep sleep and critical-register lock bits, performance monitor setup/results, PGFSM read/write/config access, RENG RAM/index/execute controls, and register-save include/exclude ranges.
- Memory controller arbiter fields under `MC_ARB_*`, covering address hashing, read/write age groups, bank mapping, burst timing, CAC weights, DRAM timing, FED and GECC controls/status/debug, lazy timers, list-manager limits, min clocks, refresh, replay, return credits, RTT training/debug windows, SQM, page/open policies, watermark mode, and group weights.
- Built-in self-test fields under `MC_BIST_*`, including auto command setup, command/control status, comparator controls, data masks/words, direction controls, start/end/mismatch addresses, read data, EDC, and status counters.
- Clock-gating and CITF fields under `MC_CG_*` and `MC_CITF_*`, including MCD/channel write enables, dataport payloads, interface credits, DAGB delay/control, internal credits, per-path clock-gating delay fields, performance monitor result bits, remaining request credits, return ordering/priority modes, watermark decrement controls, and extra client enable bits.
- MC configuration and hub-interface fields under `MC_CONFIG*` and `MC_HUB_*`, including hub clock-gating/status/idle/power metadata, read-request and write-data-path controls, credits, per-client burst/lazy/stall/blackout fields, status/availability bits, write-return controls, and MGPU/XDMA/XDP client fields.
- IO impedance and memory PHY calibration/debug fields under `MC_IMP_*`, `MC_IO_APHY_STR_CNTL_*`, `MC_IO_CDRCNTL*`, and many `MC_IO_DEBUG_*` lane/debug selector families. The visible IO-debug macros repeatedly define four 8-bit `VALUE0..VALUE3` fields for command/address/clock/DBI/DQ/DQB debug registers across D0/D1 variants.

Repeated register layouts are part of the public macro surface. Examples include `ATC_VMID0_PASID_MAPPING` through `ATC_VMID15_PASID_MAPPING`, `MC_ARB_AGE_RD/WR` group 0-7 fields, repeated hub client blocks for HDP/MCIF/RLC/SEM/SMU/UMC/UVD/VCE/VMC/XDMA paths, and the repeated `MC_IO_DEBUG_*_{D0,D1}` value-field shape.

## Control Flow

There is no runtime control flow in this chunk. The only conditional structure is the C preprocessor include guard opened at lines 23-24.

Typical consuming flow is external:

1. A GMC 6.0 implementation includes `gmc_6_0_d.h` for register addresses or indirect indexes and `gmc_6_0_sh_mask.h` for field masks/shifts.
2. Driver code uses token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or direct mask/shift expressions, to compose or decode 32-bit register values.
3. The resulting values are written to or read from GPU MMIO/indirect registers by AMDGPU, display, or power-management code.

The visible constants influence hardware programming indirectly. For example, ATS control fields can enable or disable address translation/PASID/PRI behavior; MC arbiter fields can adjust timings, credits, refresh and fairness behavior; hub fields can tune per-client read/write paths; and IO debug/calibration fields can expose or program memory PHY lane state.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its macros describe mutable hardware state in the GPU:

- ATC/ATS state: enablement, invalidation, translation request behavior, page fault logging/status, PASID to VMID mapping, aperture ranges, and L1/L2 TLB debug/status.
- GMCON state: GMC stall/clear/debug signals, stutter/self-refresh/deep-sleep policy, PGFSM control, register-save ranges, performance monitor setup, and RENG microcode/RAM controls.
- MC arbiter state: DRAM timing, read/write age rates, GECC modes and error status, replay/return-credit behavior, refresh, power management, watermarks, RTT training windows, and bank/page/rank grouping.
- MC BIST state: memory test command sequencing, address/data generation, loop counts, comparator/mismatch capture, and readback data.
- CITF/hub state: client credits, outstanding request/write status, blackout exemptions, lazy timers, max burst sizes, stall modes, watermark decrements, and availability bits for display, UVD/VCE, SMU, RLC, HDP, MCIF, VM, XDMA, and related clients.
- MC IO/PHY state: impedance calibration, APHY strength settings, CDR controls, and debug register lane values for address/command/clock/DBI/DQ/DQB groups.

Because these are preprocessor constants, local failure modes are compile-time or hardware-programming issues in consumers. A wrong mask/shift can silently set the wrong hardware bit, preserve a stale field, clear an unrelated field, or make token-pasting helpers fail to compile.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h`. This chunk supplies field layouts only; it does not define the `mm...` or `ix...` addresses needed to access the registers.
- Direct includes found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c`, `si.c`, `dce_v6_0.c`, `gfx_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c`.
- Consumers depend on common AMDGPU register access helpers and token-pasting field helpers that expect exact macro spelling in the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` forms.
- Similar generated GMC field headers exist for later hardware generations (`gmc_7_0_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, `gmc_8_2_sh_mask.h`), but GMC 6.0 values must be treated as generation-specific hardware contract data.

## Risks And Invariants

- Numeric fidelity is the central invariant. These constants are hardware ABI data; any manual edit can break memory-controller programming without obvious compile-time errors.
- Macro names are also API. Renaming, reordering generated families, or changing suffix spelling can break token-pasting users even when the numeric value is unchanged.
- Mask/shift pairs must remain paired. Missing either side can break helpers that require both definitions.
- Many repeated blocks have identical layouts across instances. Copy/paste or generator drift across VMID, hub-client, MCD, D0/D1, or DQB lane families could compile while programming the wrong instance or lane.
- Several fields use full 32-bit masks such as page addresses, RAM data, BIST data words, and debug dataports. Consumers must not assume every field is narrow or safely composable with unrelated bits.
- Hardware status/clear fields are mixed with control fields in the same generated header. Consumers need register-specific semantics from hardware documentation or surrounding driver code before writing masks that look like simple booleans.
- The source is generated-style register data. The safe maintenance path is regeneration from the authoritative ASIC register database, not local hand edits.

## Unresolved Cross-Chunk References

- Lines after this chunk complete `MC_IO_DEBUG_DQB2L_OFSCAL_D0`: this range ends at `MC_IO_DEBUG_DQB2L_OFSCAL_D0__VALUE2_MASK`, while the corresponding `VALUE2__SHIFT` and `VALUE3` mask/shift entries begin immediately after line 4470.
- The include guard is opened in this chunk, but the closing `#endif` is outside the requested range.
- Remaining `MC_IO_DEBUG_*` lane/debug families and later GMC register families are outside this chunk, so the full IO debug pattern cannot be validated from this slice alone.
- Absolute register addresses and indirect-index constants are unresolved here and must be taken from `gmc_6_0_d.h`.
- Actual programming paths, sequencing requirements, reset values, read/write side effects, and ASIC-specific workarounds are outside this macro-only chunk in the AMDGPU, display, and power-management source files that include the header.


### chunk_4577f770cf89_0002 lines 4471-9120

# Chunk Research: chunk_4577f770cf89_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 4471-9120

## Scope

This chunk is a middle slice of the generated GMC 6.0 register shift/mask header. It contains only C preprocessor constants and no structs, enums, functions, inline helpers, executable statements, or include-guard boundaries.

The slice defines 4,650 `#define` lines arranged as 2,325 `*_MASK` / `*__SHIFT` pairs. Each pair names one bitfield inside a memory-controller register and gives the field mask and least-significant-bit shift. The range starts inside the `MC_IO_DEBUG_DQB2L_OFSCAL_D0` register definition and ends inside the `MC_SEQ_TRAIN_WAKEUP_MASK` register definition, so both boundaries are partial.

## APIs And Data Defined

The public API exposed by this chunk is a generated macro namespace for GMC 6.0 bitfields. Macro names follow the shape `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Consumers combine these with matching register-offset macros from adjacent generated headers and with register access helpers that extract, compose, or update fields.

Major visible macro families:

- `MC_IO_DEBUG_*`: large debug field blocks for DQB2L, DQB3 high/low lanes, EDC, WCDR, WCK, and `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159`. Most of these registers expose four byte-wide fields named `VALUE0` through `VALUE3` at shifts 0, 8, 16, and 24.
- `MC_IO_*CNTL*` and `MC_IO_PAD_CNTL*`: memory IO pad, DPHY/APHY receive/transmit control, drive strength, VREF, loopback, power, bypass, delay, and pad clock/data gating fields.
- `MCLK_PWRMGT_CNTL`, `MC_MEM_POWER_LS`, `MC_NPL_STATUS`, `MC_PHY_TIMING*`, and `MC_PMG_*`: memory-clock power management, low-power setup/hold, delay status, PHY timing, automatic power-management commands, and MRS/EMRS command field layouts.
- `MC_RD_*`: read-client throttle and grouping fields for CB, DB, HUB, TC0/TC1, local/system/graphics/other client groups, burst settings, stall behavior, prescalers, and lazy timers.
- `MC_RPB_*`: return path/bus arbitration, BIF/XPB switching, CID queue read/write/extract controls, outstanding request debug, efficiency timers, write combining, switch counters, and RPB performance counter controls.
- `MC_SEQ_*`: memory sequencer fields for bit/byte remapping, CAS/RAS/misc timing, command generation, DRAM mode, FIFOs, IO debug, reserved words, MPLL overrides, performance counters, power-gating controls, read control, RX framing, status, supervisor control/status, timers, training, EDC thresholds, and wakeup capture/clear/control/edge/mask state.

Several families are duplicated across memory channels or instances, commonly with `_D0` and `_D1` suffixes. Other repeated blocks distinguish byte lanes (`BYTE0` through `BYTE3`), bit remap banks (`B0` through `B3`), DPHY instances (`DPHY0`, `DPHY1`), APHY/DPHY transmit paths, low-power variants (`_LP`), and training wakeup register roles (`CAPTURE`, `CLEAR`, `CNTL`, `EDGE`, `MASK`).

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow only indirectly through code that programs GMC registers:

1. A driver source includes this generated mask header and the companion GMC 6.0 offset/header files.
2. Register tables or token-pasting helper macros refer to `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants.
3. Read/modify/write helpers use the mask and shift to clear, insert, or decode specific bitfields in a 32-bit MMIO register value.
4. Hardware behavior changes after the computed values are written to memory-controller registers.

Errors in this data can therefore redirect later control decisions: an incorrect shift or mask may configure the wrong PHY lane, power state, timing field, arbitration slot, training event, or sequencer control bit while still compiling cleanly.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state layout.

Visible state domains include:

- PHY and IO debug state: byte-lane debug values, clock select, miscellaneous control, offset calibration, RX EQ, RX phase, RX VREF calibration, TX boost pull-up/pull-down, TX phase, TX slew, CDR phase size, dynamic power, and EQ power modes.
- Pad and PHY electrical state: drive strength, VREF selection, power-on/power-off bits, delay synchronization, output fall behavior, APHY/DPHY RX/TX biasing, loopback, DLL control, bypass, termination, reset, and clock-gating fields.
- Memory and power-management state: MCLK/DLL readiness, low-power setup/hold, power-management command addresses, self-refresh and stutter controls, MRS/EMRS command encodings, power-gate hardware/software controls, and idle/timing delays.
- Arbitration and client throttling state: read grouping for graphics/local/system/other clients, burst/stall behavior, RPB queue selection, PCIe ordering, outstanding request counters, write combining, and performance counter selection/status.
- Sequencer state: address mapping, channel disable, FIFO synchronization, DRAM mode flags, CAS/RAS/misc timings, low-power timing variants, bit/byte remap fields, read-control delays, RX framing maps, status bits, supervisor micro-control, test-command generation, timers, training thresholds, and wakeup capture/clear/control/mask fields.

The data is mostly 32-bit field layout. Many masks use `L`-suffixed constants such as `0xff000000L` and `0xffffffffL`; consumers should continue treating these as hardware-width constants rather than C signed arithmetic values.

## Dependencies

- The companion register-offset header for this ASIC family provides the register addresses that pair with these masks and shifts. This chunk only describes fields, not MMIO offsets.
- AMDGPU GMC register access code depends on generated naming conventions, usually through macros that paste register and field tokens together.
- Hardware-facing consumers depend on register read/write/update helpers in the AMD GPU driver, typically after including the broader ASIC register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`.
- The visible constants are part of a larger generated header guarded by `GMC_6_0_SH_MASK_H`, whose opening and closing lines are outside this range.
- The field names encode hardware concepts from the GMC memory controller, memory sequencer, PHY, and RPB blocks; exact semantic validation requires the ASIC register database or hardware documentation, not just this chunk.

## Risks And Invariants

- The primary invariant is exact fidelity to the generated hardware register map. A single wrong mask or shift can silently program the wrong bitfield and produce memory training, power, timing, or arbitration failures.
- Mask/shift pairs must remain paired by exact macro stem. In this chunk the pair count is balanced overall, but the requested boundaries split register groups: the first visible register lacks its earlier `VALUE0`, `VALUE1`, and `VALUE2_MASK` lines, and the final visible register continues after line 9120.
- Repeated structures are intentional. The `MC_IO_DEBUG_UP_*` block exposes 160 repeated four-byte debug registers, and many D0/D1 or LP/non-LP blocks reuse identical field layouts. Duplicate masks are not evidence of duplication bugs by themselves.
- Token names are part of the API. Changing suffix order, channel/instance identifiers, or spelling breaks token-pasting consumers even when the numeric value is unchanged.
- Some register families interleave related macros rather than strictly grouping all fields in semantic order; validators should key on macro stems and suffixes, not line proximity alone.
- Full-width masks such as `0xffffffffL` appear for data/status/counter words. Consumers must not assume every field is narrower than 32 bits.
- Hardware power-management, training, and PHY-control fields are high-risk because incorrect values can affect memory link stability, resume paths, or GPU initialization.

## Unresolved Cross-Chunk References

- Lines before 4471 contain the beginning of `MC_IO_DEBUG_DQB2L_OFSCAL_D0`; this chunk starts at `VALUE2__SHIFT`, so the earlier `VALUE0`, `VALUE1`, and `VALUE2_MASK` definitions are outside the range.
- Lines after 9120 contain the remainder of `MC_SEQ_TRAIN_WAKEUP_MASK`, including the `D0_DATA_FIFO_READY_WAKEUP__SHIFT` pair completion and later wakeup mask fields.
- The matching GMC 6.0 offset header and any base-address definitions are outside this chunk, so absolute register addresses cannot be resolved here.
- Driver code that consumes these masks is outside the chunk; this report infers usage from the generated AMD register-header convention.
- The authoritative generator or register database for GMC 6.0 is not visible in this slice, so unusual masks, reserved fields, and ordering choices cannot be independently proven from this chunk alone.


### chunk_48d5ad7b4edc_0003 lines 9121-11899

# Chunk Research: chunk_48d5ad7b4edc_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 9121-11899

## Scope

This chunk is the tail of the AMD GMC 6.0 shift/mask register header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable statements. The range ends with the header's closing `#endif` on line 11899.

The visible API surface is 2777 `#define` entries: 1388 `_MASK` constants and 1389 `__SHIFT` constants. The imbalance is caused by the chunk starting at the `__SHIFT` half of `MC_SEQ_TRAIN_WAKEUP_MASK__D0_DATA_FIFO_READY_WAKEUP`, whose `_MASK` half is on line 9120 outside this range.

## APIs And Data Defined

- The API is macro-only. Each register field is represented as `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`, with the mask already positioned in the target register.
- Register addresses are not defined here. The matching address API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h`, with examples such as `mmMC_SEQ_TRAIN_WAKEUP_MASK`, `mmMC_XPB_CLG_CFG0`, `mmVM_L2_CNTL`, `mmVM_L2_CNTL2`, and `mmVM_L2_CNTL3`.
- Early definitions cover memory-controller sequencer training and framing fields: wakeup masks, TSM counters/control/debug indices, TX framing for DQ/DBI/EDC/FCK across D0/D1, vendor IDs, WCDR controls, and write-control delay fields.
- Shared memory-channel and training status definitions include channel map/remap, blackout control, EDCCDR training registers, EDC status, PRBS error counters, and TSM debug counter/state registers.
- Memory VM and client-side fields include AGP aperture bounds, display-controller write hit regions, frame-buffer location/offset, L1 TLB debug/status for MB/MD/MX clients, L2 arbiter credits, and system aperture/default address registers.
- Memory-controller write arbitration fields cover client groups such as CB, DB, GFX, LCL, OTH, SYS, HUB, TC0, and TC1. These define priority, urgent, stall, and request/return behavior masks.
- Crossbar fields cover address decoding, arbitration, tri-remap, performance monitor controls/results, read/write request and return credits, remote/two-channel controls, and spare registers.
- XPB fields are the largest family in this chunk. They define CLG entries, clock gating, interface config/status, loopback address, miscellaneous configuration, P2P BARs, peer system BARs, performance knobs, pipe status, router destination/source apertures, sticky status, sub-control, uncorrectable thresholds, WCB config/status, and XDMA peer/router equivalents.
- MPLL fields expose memory PLL control/status: analog-digital function control, DQ status, functional controls, sequencer microcode words, spread-spectrum controls, and timing registers.
- Final VM fields cover context 0/1 controls and fault handling, page-table base/start/end/default/fault addresses, page-table base addresses for contexts 2-15, context disable bits, dummy-page fault controls, invalidation request/response domains, VM L2 cache controls, identity apertures, PRT apertures, and PRT fault-disable/store-invalid-entry controls.

## Control Flow

There is no direct software control flow in this chunk. Runtime behavior is created by consumers that include this header, combine these masks/shifts with register offsets, and perform MMIO reads, writes, polls, or read-modify-write operations.

The implied hardware control paths are visible in the register names:

- Sequencer and training macros configure or observe wakeup causes, TSM state, WCDR/PRBS operation, write delays, EDC status, and PRBS error counts.
- VM macros configure address translation, page-table context enablement, protection-fault reporting/defaulting, dummy-page behavior, invalidate request/response handshakes, L2 cache behavior, and PRT handling.
- Crossbar and XPB macros configure routing, BAR mapping, credit limits, arbitration, peer-to-peer apertures, XDMA peer routes, flush behavior, and sticky/status reporting.
- MPLL macros configure or observe PLL enable/reset, spread spectrum, function controls, DQ status, and sequencer microcode values.

## State And Data Effects

- The chunk itself has no C state and causes no runtime side effects; it only defines symbols for compilation.
- The macros describe mutable hardware state in GMC 6.0. Writes through these fields can affect memory training, DRAM write timing, memory-controller arbitration, crossbar routing, peer-to-peer BAR apertures, VM translation, VM fault handling, TLB/L2 invalidation, and memory PLL behavior.
- Status-like fields include TSM `DONE`/`ERR`, EDC status, PRBS error fields, TLB debug/status fields, XPB interface/pipe/WCB/sticky status, VM fault status, VM invalidate response, VM L2 busy state, and MPLL status fields.
- Many fields are repeated per instance or per context: D0/D1 memory channels, byte lanes, contexts 0-15, invalidation domains 0-15, CLG entries 0-36, P2P BARs 0-7, peer system BARs 0-9, router destination maps, and XDMA route maps. Correct interpretation depends on preserving the suffix-to-register mapping.

## Dependencies

- `gmc_6_0_d.h` supplies the register offsets that pair with these field masks. This header alone cannot address hardware registers.
- AMDGPU register access helpers outside this header perform the actual MMIO operations. Visible direct include users include `amdgpu/gmc_v6_0.c`, `amdgpu/si.c`, `amdgpu/gfx_v6_0.c`, `dce_v6_0.c`, `display/dc/resource/dce60/dce60_resource.c`, and `pm/legacy-dpm/si_dpm.c`.
- The file depends on the include guard opened before this chunk; only the closing `#endif` is visible here.
- Cross-version GMC headers (`gmc_7_0_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, `gmc_8_2_sh_mask.h`) contain similar macro families but are not interchangeable. Field presence and bit layout can differ by ASIC generation.
- Hardware semantics, valid enumerated values, reset values, read/write permissions, and side effects are not encoded in this macro-only file.

## Risks And Invariants

- Boundary risk: line 9121 is only the shift definition for `MC_SEQ_TRAIN_WAKEUP_MASK__D0_DATA_FIFO_READY_WAKEUP`; its mask is outside this chunk on line 9120.
- End-of-file risk: line 11899 closes the include guard. Any generated merge or extraction must preserve that this chunk is the file tail, not a standalone header body.
- Mask/shift correctness is critical. A typo compiles normally but can program the wrong hardware bits during memory setup, VM setup, PLL setup, or invalidation.
- Repeated register families are copy/paste sensitive. Context numbers, channel suffixes, CLG indices, BAR indices, and invalidate domain numbers must not be normalized or reordered by downstream tooling.
- Reserved and debug-like fields are exposed as ordinary masks. Consumers should preserve unrelated bits during read-modify-write operations and avoid writing reserved/debug fields unless required by an ASIC-specific sequence.
- VM and XPB fields affect address translation and routing. Incorrect values can cause GPU page faults, stale translations, invalid peer apertures, or misrouted memory transactions.
- PLL and memory-training fields are timing-sensitive. Incorrect writes can destabilize memory clocks or training sequences.
- Some field names contain repeated words such as `*_MASK_MASK`; this is part of the generated naming contract and should not be "cleaned up" by hand.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `MC_SEQ_TRAIN_WAKEUP_MASK`, including `ALLOWSTOP*`, `D0_ARF_WAKEUP`, `D0_CMD_FIFO_READY_WAKEUP`, and the missing `D0_DATA_FIFO_READY_WAKEUP_MASK` definition.
- Whole-file context before this chunk contains the file prologue, include guard opening, generation context if any, and earlier GMC register field families.
- Companion offset context in `gmc_6_0_d.h` is required to map these field names to actual MMIO addresses.
- Runtime consumers outside this header determine which fields are read-only, write-only, self-clearing, preserved, or sequenced with waits/polls.

