# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3c02f76d94aa_0001: lines 1-5206
- chunk_647b2063e45b_0002: lines 5207-10159
- chunk_065de533430f_0003: lines 10160-14416

## Synthesized Findings

### chunk_3c02f76d94aa_0001 lines 1-5206

# Chunk Research: chunk_3c02f76d94aa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`  
Line range: 1-5206

## Scope Summary

This chunk is the opening 5,206 lines of the generated-style GMC 7.1 register bitfield mask header. It contains the license block, include guard, and roughly 5,181 `#define` entries for register field masks and shifts. The exported API is entirely preprocessor constants following the pattern:

- `REGISTER__FIELD_MASK`
- `REGISTER__FIELD__SHIFT`

There are no C functions, structs, enums, inline helpers, includes, conditional feature branches, or executable statements in this chunk. Consumers are expected to combine these constants with register offsets from adjacent ASIC register definition headers and with driver register read/write helpers elsewhere in the AMDGPU DRM tree.

## API Surface In This Chunk

The chunk exposes bit layout constants for a broad part of the GMC 7.1 memory-controller register space. The visible register families include:

- `MC_CONFIG` and `MC_CG_CONFIG` fields for enabling memory controller data paths, channel/write enables, read enables, SRBM/indexed access, and clock-gating indexing.
- Large `MC_ARB_*` groups for memory arbitration, DRAM timing, refresh, aging, watermarking, replay, ECC/GECC, read/write return credits, busy status, power management, address swizzling, bank mapping, hashing, rank/timing controls, channel arbitration, and performance IDs.
- `MC_CITF_*`, `MC_RD_*`, and `MC_WR_*` groups for client interface controls, DAGB delay, credits, traffic classes, read/write group assignment, local/global group mappings, stalling, lazy timers, blackout exemptions, and CITF performance monitor fields.
- `MC_HUB_*` groups for hub power, clock gating, status, idle status, read-request paths, write data path paths, bypass/global controls, endpoint-specific request and write-data queues, credits, backpressure, and hub-side client blocks such as `SDMA`, `HDP`, `RLC`, `VCE`, `UVD`, `VMC`, `SMU`, `ACPG`, `ACPO`, `ISP`, and MCD channels.
- `MC_RPB_*` groups for request path buffer configuration, BIF/PCIe ordering, queue selection, write combining, queue CID programming, performance counter control/status, and TCI controls.
- `MC_SHARED_*`, `MC_RD_GRP_*`, and `MC_WR_GRP_*` groups for channel mapping/remapping and read/write client grouping.
- `MC_VM_*` groups for framebuffer and AGP aperture locations, system aperture defaulting, DC write hit regions, L1 TLB debug/status fields, TLB controls, steering, and aperture-related address fields.
- `MC_XPB_*` groups for crossbar/path buffer routing apertures, destination maps, cache line gather configuration, local-buffer compare/mask fields, uncacheable thresholds, write-combine buffers, peer-to-peer BAR configuration, peer system BARs, sticky status, interface status/configuration, pipe status, sub-control, and later `CLG_CFG` instances.
- `MC_XBAR_*` groups for address decode, remote request enable, request/return credits, channel remap, two-channel configuration, arbitration, performance monitor thresholds/results, and spare fields.
- Generic performance counter low/high and configuration registers for `MC_CITF`, `MC_HUB`, `MC_RPB`, `MC_MCBVM`, `MC_MCDVM`, `MC_VM_L2`, `MC_ARB`, and `ATC`.

All macros are numeric constants. Most registers have one `_MASK` and one `__SHIFT` macro per field; full-register fields use masks such as `0xffffffff` with shift `0x0`. Repeated register families use the same internal field layout across numbered instances, for example `MC_XPB_CLG_CFG0` through `MC_XPB_CLG_CFG36`, `MC_HUB_PERFCOUNTER0_CFG` through `MC_HUB_PERFCOUNTER3_CFG`, and similar performance-counter blocks.

## Control Flow

There is no runtime control flow. The only preprocessor control flow visible is the include guard:

- `#ifndef GMC_7_1_SH_MASK_H`
- `#define GMC_7_1_SH_MASK_H`

The closing `#endif` is not in this chunk. Because this chunk is only the first segment of the full header, the include guard remains open at line 5206 and must be resolved by later chunks.

At build time, including this header makes all visible mask and shift constants available to translation units. No macros in this range expand to expressions with side effects, statements, or other macro calls.

## State And Hardware Semantics

This header does not own software state. Its constants describe hardware register state that other driver code can read, write, mask, shift, and compose. The state represented by this chunk is memory-controller state, including:

- Channel and memory data path enablement for MCD channels `MCDW`, `MCDX`, `MCDY`, `MCDZ`, `MCDS`, `MCDT`, `MCDU`, and `MCDV`.
- Arbitration state for read/write priority, group weights, aging rates, refresh handling, timing windows, DRAM geometry, replay behavior, busy flags, return credits, and power-management overrides.
- ECC and GECC state, including correctable/uncorrectable status and clear bits, FED status, RMW read error status, replay behavior, and debug injection controls.
- Hub read request and write data path state, including per-client watermarks, bypass controls, available/full flags, deadlock warnings, global request/return credits, and per-client routing controls.
- VM aperture state, including framebuffer base/top, AGP top/bottom/base, system aperture logical page numbers, DC write hit regions, L1 TLB controls/debug/status, and steering.
- Crossbar and XPB state for routing windows, peer-to-peer BARs, peer system BARs, client gather routing, cache line gather configuration, interface/pipe status, and credit accounting.
- Performance counter state, including low/high counter words, compare values, selector ranges, modes, enable bits, clear bits, and threshold/result registers.

The masks and shifts are tightly coupled to hardware bit positions. A single incorrect constant can cause register writes to modify the wrong field, leave required bits unchanged, or misdecode status.

## Dependencies

Visible direct source dependencies are minimal:

- The chunk has no `#include` directives.
- The exported constants depend only on the C preprocessor and fixed-width integer literal handling by the compiler.
- The values implicitly depend on the GMC 7.1 hardware register specification and on matching register-offset definitions outside this chunk.
- The naming convention implies pairing with other AMD ASIC register headers, especially a register-address header for the same GMC version. This chunk alone does not provide register addresses, only bitfield masks and shifts.

Downstream code must supply the actual register offsets, MMIO access functions, and helper macros used to write `(value << SHIFT) & MASK` style fields.

## Risks And Edge Cases

- Generated header drift is the primary risk. These constants likely mirror hardware documentation; manual edits or partial regeneration can silently break low-level register programming.
- The line range ends in the middle of a repeated performance-counter block. `MC_MCBVM_PERFCOUNTER3_CFG` is incomplete in this chunk: only `PERF_SEL` and `PERF_SEL_END` mask/shift pairs are visible by line 5206. Its `PERF_MODE`, `ENABLE`, and `CLEAR` fields are expected to continue in the next chunk based on the preceding `*_PERFCOUNTER*_CFG` pattern.
- The include guard is opened but not closed in this chunk, so syntax completeness depends on later chunks.
- Many register families are repeated with near-identical layouts. Copy, generation, or review mistakes are easy to miss because differences are often only instance numbers or client names.
- Some fields cover reserved/debug bits, for example `RSV_*`, `DEBUG_RSV`, `TBD_FIELD`, spare registers, sticky fields, and debug controls. Driver code should avoid assuming stable public behavior for those fields unless supported by the hardware spec.
- Several macros expose write-clear, clear, sticky, status, or error-control fields. Misusing status and clear bits can drop hardware error evidence or trigger unintended state transitions.
- Large full-width masks such as `0xffffffff` are untyped integer constants. Consumers should cast or use unsigned-safe helper macros where required to avoid signedness warnings or truncation in narrower contexts.
- The presence of power, blackout, stutter, refresh, and clock-gating fields means register programming order matters in consumers, even though this header itself contains no ordering logic.

## Unresolved Cross-Chunk References

- Later chunks must provide the remainder of this header, including the closing include guard and the continuation of `MC_MCBVM_PERFCOUNTER3_CFG`.
- Later chunks may define the rest of the generic performance-counter families, VM L2 fields, ATC fields, and any remaining GMC 7.1 register bitfield families not visible in lines 1-5206.
- The actual register addresses are not visible here. They must be resolved from companion headers or source files outside this chunk.
- The semantic meaning of many numeric encodings, such as arbitration modes, TLB system access modes, peer BAR sizes, performance counter modes, and destination selections, is not defined in this header. That interpretation must come from hardware documentation or consumer code in other chunks/files.


### chunk_647b2063e45b_0002 lines 5207-10159

# Chunk Research: chunk_647b2063e45b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`
Line range: 5207-10159

## Scope

This chunk is a middle slice of the generated GMC 7.1 register field mask/shift header. It contains only C preprocessor `#define` constants for register bitfields. There are no functions, structs, enums, inline helpers, include directives, or executable statements in the requested range.

The chunk starts inside `MC_MCBVM_PERFCOUNTER3_CFG`, after that register's `PERF_SEL` and `PERF_SEL_END` definitions from the previous chunk. It then covers MCDVM/ATC/VM perf counters, ATC/ATS translation and fault controls, VM L2/context controls, GMCON power/stutter controls, MC sequencer timing and DRAM training fields, IO PHY controls, BIST fields, MC sequencer status/supplemental/debug fields, MPLL controls, and the beginning of the `MC_IO_DEBUG_UP_*` series. The chunk ends on `MC_IO_DEBUG_UP_37__VALUE3_MASK`; the matching shift macro is on the next source line outside this range.

## APIs And Data Defined

- The public API surface is 4,953 `#define` directives: 2,477 `*_MASK` constants and 2,476 `*__SHIFT` constants.
- Macro names follow the generated AMD register-field convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The constants describe bit layout only. The matching register offsets are in `gmc_7_1_d.h`, commonly using `mm<REGISTER>` names, and consumers combine those offsets with these field masks through register access helpers.
- Single-bit fields use one-bit masks such as `ENABLE`, `CLEAR`, `DISABLE_ATC`, `BUSY`, and `ENABLE_CONTEXT`; multi-bit fields use wider masks plus a shift, such as `PERF_SEL`, `VMID`, `PAGE_TABLE_BLOCK_SIZE`, DRAM timing values, PHY drive/termination values, and MPLL divider/control fields.

Major visible register families include:

- Performance counters: MCBVM tail, MCDVM counters 0-3, ATC counters 0-3, VM L2 counters 0-1, result-control registers for MC CITF/HUB/RPB/MCBVM/MCDVM/VM L2/MC ARB/ATC, and CHUB ATC counter/result definitions.
- ATC/ATS and VMID/PASID mapping: ATC VM aperture low/high/control fields, ATS enable/disable/debug/status/fault fields, default page controls, ATC L1/L2 controls and debug/status fields, and VMID0-15 PASID mappings plus update status bits.
- GMCON and VM: GMCON RENG RAM/index/execute, miscellaneous stutter/deep-sleep/register-save/power-gate fields, GMCON perf monitors, PGFSM controls, VM L2 controls/status, VM context 0/1 control/fault fields, context 0-15 page-table base addresses, invalidation request/response bits, PRT apertures, context disable bits, and VM debug/cg/identity aperture fields.
- Memory controller sequencer and DRAM timing: `MC_SEQ_CNTL*`, `MC_SEQ_DRAM*`, RAS/CAS/misc/PMG timing, read/write control, PMG command/config/auto-command, impedance controls, wakeup/training/EDC/PRBS fields, FIFO control, TX/RX framing, pad controls, BIST command/control/address/compare/data/mismatch/readback fields, perf counters, status, vendor/reserve/supplemental fields, byte/bit remap, low-power timing variants, TCG/TSM/timer/error insertion, PHY timing, MPLL/MCLK/DLL fields, and power-gating hardware/software controls.
- Debug access windows: TSM debug index/data/counters/flags/byte counters/state/breakpoint, IO debug index/data, and `MC_IO_DEBUG_UP_0` through the visible part of `MC_IO_DEBUG_UP_37`.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow only indirectly through code that includes the header and uses the constants to construct register values.

The typical consuming flow is:

1. A CIK/GMC/DCE/SDMA/KFD or power-management source file includes `gmc/gmc_7_1_d.h` for register offsets and `gmc/gmc_7_1_sh_mask.h` for fields.
2. Code reads or builds a 32-bit register value using `RREG32`, `WREG32`, and helper macros such as `REG_SET_FIELD`.
3. The helper macro token-pastes the register and field names to select `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is written to hardware, or a read value is decoded for decisions, initialization, reset, VM setup, interrupt/fault handling, display resource setup, or power management.

Examples visible in nearby consumers include `gmc_v7_0.c` setting `VM_L2_CNTL`, `VM_L2_CNTL3`, `VM_CONTEXT0_CNTL`, and `VM_CONTEXT1_CNTL` fields, and `cik.c` saving/restoring GMCON registers while masking `GMCON_MISC__RENG_EXECUTE_ON_REG_UPDATE_MASK` and `GMCON_MISC__STCTRL_STUTTER_EN_MASK`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that control how later code manipulates hardware MMIO register bits.
- Affected hardware state includes ATC/ATS address translation behavior, VM L2 cache and fault policy, VM context enable/page-table/fault-save behavior, GMCON stutter/reset/power-gate behavior, MC DRAM timing/training/BIST state, IO PHY drive/receive/clocking controls, PLL/MCLK programming, and performance/debug counter selection and capture.
- Several register groups encode repeated instance state. VM contexts, VMID/PASID mappings, perf counter instances, data channels `D0/D1`, byte/bit lanes, BIST data words, and IO debug slots all rely on exact instance numbers in macro names.
- Mask/shift pairs are expected to be used together. Using a mask from one generated ASIC revision with a shift from another, or using a `gmc_7_1_d.h` offset with another revision's mask header, can compile but program the wrong bitfield.

## Dependencies

- Direct include users found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c`, `cik_sdma.c`, `gmc_v7_0.c`, `amdgpu_amdkfd_gfx_v7.c`, `dce_v8_0.c`, `sdma_v2_4.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c`, and powerplay files `ci_baco.c` and `ci_smumgr.c`.
- The matching offset/header dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_d.h`, included alongside this file by the visible consumers.
- Register manipulation depends on AMDGPU/DC helper macros and functions such as `RREG32`, `WREG32`, `REG_SET_FIELD`, and `REG_GET`-style helpers. This chunk provides the generated field constants those helpers expand to.
- Neighbor GMC mask headers, especially `gmc_7_0_sh_mask.h`, define similar field names and values for related ASICs. They are useful comparison references but are separate hardware contracts.
- Runtime semantics depend on external hardware documentation or generator inputs for GMC 7.1; this header records the generated result but not the source schema or rationale.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift silently changes hardware programming while preserving C syntax and often preserving compilation.
- Exact macro spelling is an API. Token-pasting consumers depend on register and field names matching offset macros and helper expectations.
- Mask/shift pairing must stay intact. Most fields appear as adjacent `MASK` and `SHIFT` definitions; chunk boundaries can split a pair or a repeated register block.
- Some fields are safety-critical for memory management and reset paths: VM context/fault fields can affect GPU virtual memory behavior, ATS/ATC fields can affect translation/fault routing, and GMCON/MC sequencer/PHY fields can affect memory controller stability.
- Repeated generated blocks are easy to mis-edit. Copying a field between VM contexts, perf counter instances, D0/D1 channels, byte lanes, BIST data words, or IO debug entries could compile but address the wrong hardware lane or instance.
- Debug, test, BIST, training, and PLL/PHY fields can be hazardous if enabled unintentionally by consumers; the header does not encode access restrictions or sequencing requirements.
- This line range is not a standalone complete header. It lacks the include guard open/close and includes partial register groups at both ends.

## Unresolved Cross-Chunk References

- Lines 5203-5206 immediately before this chunk contain `MC_MCBVM_PERFCOUNTER3_CFG__PERF_SEL` and `PERF_SEL_END` mask/shift definitions. This chunk contains only the later `PERF_MODE`, `ENABLE`, and `CLEAR` fields for that same register.
- Line 10160 immediately after this chunk contains `MC_IO_DEBUG_UP_37__VALUE3__SHIFT`; lines after that continue with `MC_IO_DEBUG_UP_38` and likely the rest of the IO debug register series.
- Earlier chunks define the file license, include guard, initial register-field blocks, and the missing beginning of the MCBVM performance-counter group.
- Later chunks define the remainder of IO debug and any subsequent GMC 7.1 register-field blocks plus the closing include guard.
- The offset definitions in `gmc_7_1_d.h`, the implementations of `REG_SET_FIELD`/`REG_GET` helpers, and the actual C call paths that sequence these hardware writes are outside this chunk.


### chunk_065de533430f_0003 lines 10160-14416

# Chunk Research: chunk_065de533430f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`
Line range: 10160-14416

## Scope And Purpose

This chunk is the tail of the generated AMD GMC 7.1 shift/mask header. It exports preprocessor constants that describe bitfield masks and shifts for memory-controller, memory-I/O debug, sequencer, data-loopback, and arbitration registers. There are no C functions, structs, enums, executable statements, local variables, or direct include statements in this range.

The visible API surface is entirely macro based:

- `<REGISTER>__<FIELD>_MASK` defines the bit mask for a hardware register field.
- `<REGISTER>__<FIELD>__SHIFT` defines the bit offset for the same field.
- Most `MC_IO_DEBUG_*` registers in this chunk use four byte-wide fields, `VALUE0` through `VALUE3`, with masks `0xff`, `0xff00`, `0xff0000`, and `0xff000000` and shifts `0x0`, `0x8`, `0x10`, and `0x18`.

The chunk contains 4255 `#define` lines. Line 10160 starts in the middle of `MC_IO_DEBUG_UP_37`, so that register's earlier `VALUE*` definitions are outside this chunk. Line 14416 closes the header guard with `#endif /* GMC_7_1_SH_MASK_H */`.

## Register Family Map

- Lines 10160-11136: tail of the indexed `MC_IO_DEBUG_UP_*` family, from the final `VALUE3__SHIFT` for `MC_IO_DEBUG_UP_37` through complete `MC_IO_DEBUG_UP_38` to `MC_IO_DEBUG_UP_159` byte-lane mask/shift definitions.
- Lines 11137-13904: `MC_IO_DEBUG_*` register fields for memory PHY/debug lanes and signals. Families cover `DQB0L/H` through `DQB3L/H`, `DBI`, `EDC`, `WCK`, `CK`, `ADDRL/H`, `ACMD`, `CMD`, `WCDR`, and related controls such as `MISC`, `CLKSEL`, `OFSCAL`, `RXPHASE`, `TXPHASE`, `RX_VREF_CAL`, `TXSLF`, `TXBST_PD`, `TXBST_PU`, `RX_EQ`, `CDR_PHSIZE`, `RX_EQ_PM`, and `RX_DYN_PM` for `D0` and `D1` where applicable.
- Lines 13905-14078: `MC_SEQ_*` sequencer fields for pipe delay, clock-gating/programming force controls, G5 power-down/wakeup command/control, sequencer sideband register read/status, PHY register broadcast masks, power-management dynamic-voltage-scaling commands, and DLL standby timing. Many registers have normal and `_LP` low-power variants with matching fields.
- Lines 14079-14206: `MC_DLB_*` data-loopback, PRBS, FIFO, sweep, configuration, write-mask, and status fields. These include enable/reset bits, PRBS run/error controls, checker/generator selection, channel configuration, FIFO pointer/strobe controls, sticky error bits, lock/sweep-done status, and eight full-width miscellaneous status registers.
- Lines 14207-14414: `MC_ARB_HARSH_*` memory-arbiter harsh-priority fields for read and write paths. These include enable masks for transaction/bandwidth/fixed/starve priorities, high/low threshold groups, bandwidth period/count groups, saturation groups, and final read/write control fields such as forced highest priority, round-robin, bank-age-only, legacy mode, catch-up, stall mode, forced stalls, and performance monitor selection.
- Line 14416: header guard close.

## API Surface

These macros are consumed by low-level AMDGPU register programming code that reads, writes, or updates individual fields in GMC 7.1 registers. They are normally paired with offset/address headers that name the register address, while this file names only the field positions inside each register.

Important exported macro groups:

- `MC_IO_DEBUG_UP_<n>__VALUE[0-3]_*`: generic 8-bit debug payload fields for indexed UP debug registers.
- `MC_IO_DEBUG_<lane/control>_<D0|D1>__VALUE[0-3]_*`: byte-lane encodings for PHY debug controls across data byte lanes, DBI, EDC, clocks, address/command lanes, WCK/WCDR, equalization, VREF, phase, offset calibration, and dynamic power-management controls.
- `MC_SEQ_CNTL_3__*`: pipe delay and force/control bits, including `REPCG_EN_D0/D1`, `FCK_FRC`, `DBI_FRC`, `PRGRM_CDC`, `DQS_FRC`, `DQS_FRC_PAT`, `IDSC_EN`, and `CAC_EN`.
- `MC_SEQ_G5PDX_*`: GDDR5 power-down exit/control fields and full 32-bit command payload registers, with `_LP` mirrors.
- `MC_SEQ_SREG_*` and `MC_SEQ_PHYREG_BCAST__*`: sideband register read/status and broadcast channel/mask selection.
- `MC_SEQ_PMG_DVS_*` and `MC_SEQ_DLL_STBY*`: power-management DVS command fields and DLL standby enable/timing controls.
- `MC_DLB_*`: data-loopback and PRBS control/status fields, including whole-register `DATA` and error-limit fields.
- `MC_ARB_HARSH_*`: read/write arbiter priority, bandwidth, saturation, threshold, and control fields split across group 0-3 and group 4-7 registers.

## Control Flow

There is no runtime control flow. The only ordering is declarative and generated:

1. Register field masks and shifts appear in adjacent pairs for each field.
2. Repeated debug registers pack four 8-bit `VALUE` fields into one 32-bit register.
3. Many families are mirrored across channel/data-slice suffixes (`D0`, `D1`) or read/write suffixes (`_RD`, `_WR`).
4. The file ends with the surrounding include guard close.

The chunk boundary interrupts declarative state: the first visible line is only `MC_IO_DEBUG_UP_37__VALUE3__SHIFT`, whose matching mask and earlier values are before line 10160.

## State And Data Model

This header stores no mutable software state. It models hardware register layout as compile-time constants. The represented hardware state includes:

- Memory-I/O debug state for indexed debug registers and lane-specific PHY controls.
- Per-channel or per-data-slice tuning state for clocks, phase, transmit boost pull-up/pull-down, self settings, equalization, offset calibration, VREF calibration, CDR phase sizing, and dynamic power modes.
- Memory sequencer state for pipe timing, clock-gating/force controls, sideband register access, broadcast selection, G5 power-down exit sequencing, DVS commands, and DLL standby timing.
- Data-loopback state for PRBS generation/checking, FIFO reset/synchronization, sweep timing, channel masks, status collection, and sticky error reporting.
- Memory-arbiter harsh-priority state for traffic-class enablement, per-group high/low/bandwidth/saturation parameters, and read/write harsh-control behavior.

Because masks and shifts are the public contract, callers must keep each `*_MASK` with its matching `*__SHIFT`. A wrong pair can silently encode or decode the wrong bitfield while still compiling cleanly.

## Dependencies And Integration Points

Direct dependencies are limited to the C preprocessor and the header guard that was opened earlier in the file. Practical dependencies are external:

- Register offset headers identify the MMIO address corresponding to each register name; this chunk only describes fields.
- AMDGPU register helper macros/functions use these masks and shifts to construct read-modify-write values.
- Hardware initialization, memory training, power-management, diagnostics, and arbitration code may depend on exact bit positions matching the GMC 7.1 register database.
- Generated tooling must preserve naming patterns such as `MASK_MASK` fields (`MC_DLB_SETUPFIFO__SYNC_RST_MASK_MASK`, `MC_SEQ_PHYREG_BCAST__DQ_MASK_MASK`) because the doubled `MASK` is part of the generated field name, not a typo.

## Risks

- Boundary truncation: `MC_IO_DEBUG_UP_37` is incomplete in this chunk, so a merged report must combine preceding lines for a complete field list.
- Generated-header drift: these constants are likely generated from hardware descriptions; hand edits or regeneration from the wrong ASIC database would compile but misprogram registers.
- Repeated byte-lane pattern risk: most debug registers share identical four-byte field layouts, making copy/paste, script, or table-generation off-by-one errors hard to spot by inspection.
- Mirrored-family mismatch: `_D0`/`_D1`, `_LP`, `_RD`/`_WR`, and group 0-3 versus group 4-7 definitions are structurally similar but target different hardware state.
- Field-name ambiguity: generated names ending in `MASK_MASK` are legitimate fields whose names contain `MASK`; simplistic parsers may collapse or rename them incorrectly.
- Full-width masks: definitions such as `*_DATA_MASK 0xffffffff` or `PRBS_ERR_CNT_LIMIT_MASK 0xffffffff` must be treated as 32-bit fields, not absent subfields.
- Include-guard close: line 14416 belongs to the whole header, so chunk-local consumers should not infer that the entire file starts in this chunk.

## Unresolved Cross-Chunk References

- The complete `MC_IO_DEBUG_UP_37` definition is before line 10160.
- Earlier chunks define the header guard opening and preceding GMC 7.1 register-field families; this chunk only contains the tail of the file.
- Matching register offset definitions are not in this `*_sh_mask.h` chunk and are needed to identify actual MMIO addresses.
- Call sites that interpret these fields, including memory training, DLB/PRBS diagnostics, DVS sequencing, and arbiter configuration, are outside this generated header.

