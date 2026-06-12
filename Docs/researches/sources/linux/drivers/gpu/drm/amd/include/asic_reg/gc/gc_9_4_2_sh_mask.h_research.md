# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6f66f4946ed3_0001: lines 1-2462
- chunk_2785e2936131_0002: lines 2463-4873
- chunk_77da629ac2e2_0003: lines 4874-7291
- chunk_69b0ee3af3df_0004: lines 7292-9802
- chunk_4207d829a486_0005: lines 9803-12229
- chunk_d37a8a48a9e3_0006: lines 12230-14842
- chunk_15a468d8eb3a_0007: lines 14843-17362
- chunk_1dfbe712ec10_0008: lines 17363-19708
- chunk_82723f9523fa_0009: lines 19709-22073
- chunk_2ffb0d40390c_0010: lines 22074-24633
- chunk_a5fe524cbcce_0011: lines 24634-27053
- chunk_db205cf272b6_0012: lines 27054-29435
- chunk_82c1d94f1b1b_0013: lines 29436-31960
- chunk_cc11acbb1f71_0014: lines 31961-33003

## Synthesized Findings

### chunk_6f66f4946ed3_0001 lines 1-2462

# Chunk Research: chunk_6f66f4946ed3_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 1-2462

## Scope

This chunk is the opening slice of the generated GC 9.4.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_gc_9_4_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfields.

The content is data-only preprocessor API: it has no functions, structs, enums, inline helpers, or executable statements. The visible address blocks are `didtind`, `gc_cpdec`, and the beginning of `gc_cppdec`. The chunk ends inside the `CP_INT_STATUS_RING2` register definition; the remaining `CP_INT_STATUS_RING2` masks, the next `CP_ME_F32_INTERRUPT` section, later register blocks, and the closing include guard are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The shift macros hold bit positions, while mask macros hold the corresponding already-shifted bit masks used by AMDGPU register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- This chunk has 2,157 visible `#define` lines: 1,086 `__SHIFT` definitions, 1,070 `_MASK` definitions, and one include-guard define.
- The macro names are grouped by hardware register comments. Each register usually has all field shifts first, then all field masks.
- Full-width data/status fields use `0xFFFFFFFFL` masks. Narrow address or pointer fields often use masks such as `0x000FFFFFL`, `0x0000FFFFL`, or aligned-address masks such as `0xFFFFFFFCL`.

Major visible register families include:

- `didtind` dynamic current/power throttling and EDC controls for SQ, DB, TD, and TCP blocks: control enable/reset bits, phase offsets, high-power thresholds, stall delay and release parameters, throttle policies, stall patterns, MPD scale factors, weights, EDC status/overflow/rolling power delta counters, performance counters, min/max power limits, and EDC thresholds.
- `gc_cpdec` command processor decode/status registers: CPC/CPF status and busy bits, stalled-state diagnostics, GRBM free counts, private-violation addresses, MEC and ME control bits, header dumps, scratch index/data, CE/DE counters, CP busy/stat registers, instruction pointers, context status, ROQ/STQ/MEQ thresholds and availability counters, ring read pointers, write-pointer delay/poll controls, command index/data, ROQ/CE queue status, and privilege interrupt debug bits.
- `gc_cppdec` command processor packet/decode and ring-management registers: EOP queue wait time, CPC MGCG sync control, interrupt info/address/PASID, virtualization and graphics error state, CPG/CPC/CPF UTCL1 controls, AQL SMM status, ring base/control/read-pointer/write-pointer registers, ring buffer size masks, write-pointer poll address, CP interrupt enable/status registers, device ID, pipe/ring priority controls, fatal error flags, VMID routing, doorbell control/ranges, UTCL1 error halt flags, ring 1/2 base/control/address/active fields, and per-ring interrupt enable/status groups.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through compile-time constants used by register-field accessor macros.

The usual consuming flow is:

1. GC 9.4.2 code includes `gc/gc_9_4_2_offset.h` and this matching `gc/gc_9_4_2_sh_mask.h`.
2. Driver code identifies a register with offset macros from the offset header and field macros from this header.
3. Helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` token-paste or reference `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The resulting values are used to pack, unpack, update, or test MMIO register values through SOC15/AMDGPU read/write paths.

Because this header supplies field layout rather than logic, a wrong constant changes later control flow indirectly: a register write can set the wrong bit, clear the wrong interrupt, reset the wrong CP engine, target the wrong ring doorbell setting, or misread diagnostic state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state fields. Consumers use them to read or update GPU MMIO state for DIDT/EDC power throttling, command processor queues, interrupt routing, ring buffers, doorbells, VMID assignment, UTCL1 behavior, and CP diagnostic counters.
- Several fields are write-control bits with direct state effects when consumed, for example enable/reset/halt/step bits in DIDT, MEC, ME, CP interrupt, ring buffer, and doorbell registers.
- Several fields are read-only or diagnostic by use pattern, for example busy/stalled status, event counters, overflow counters, error flags, instruction pointers, queue availability, and read/write pointer status fields.
- The header relies on paired shift/mask consistency. The mask must match the bit width implied by the shift, and helper macros assume both names exist for each field.

## Dependencies

- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`; both include this header with `gc/gc_9_4_2_offset.h`.
- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h` supplies register addresses; this file supplies only bitfield positions and masks.
- Consumers depend on AMDGPU/SOC15 register access infrastructure from files such as `amdgpu.h`, `soc15.h`, and `soc15d.h`.
- Field packing/unpacking depends on helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, which require exact macro naming.
- Hardware semantics are external to the header and come from the GC 9.4.2/Aldebaran register specification or generator inputs.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt power management, command processor scheduling, interrupt handling, VMID routing, doorbell programming, or diagnostic reads.
- Macro names are part of the API. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value is unchanged.
- Shift/mask pairs must stay synchronized. Adding only a shift or only a mask generally breaks helper use or causes incorrect packing/unpacking.
- Repeated register shapes across SQ/DB/TD/TCP and ring0/ring1/ring2 are intentional. A duplicate-value check must account for repeated hardware block templates rather than assuming copy-paste errors.
- Some identifiers preserve generated spelling, including `CP_CPC_BUSY_STAT__MEC1_SEMAPOHRE_BUSY_*` and `MEC2_SEMAPOHRE_BUSY_*`. Correcting spelling manually would be an API-breaking change unless all consumers and generated sources are updated together.
- `L`-suffixed hexadecimal constants are intended for C preprocessor use. Changing types or suffixes can affect warnings, sign extension, or helper macro behavior in 32-bit register operations.
- This chunk is not a standalone syntactically complete header: the include guard opens here and closes much later in the file.

## Unresolved Cross-Chunk References

- The requested range stops at line 2462 inside `CP_INT_STATUS_RING2`; its mask definitions start immediately after this chunk and are needed for complete ring2 interrupt status coverage.
- The next visible section after this chunk is `CP_ME_F32_INTERRUPT`, followed by more CP/MEC interrupt, power, ECC, context, and later address-block definitions.
- Absolute register access cannot be resolved from this chunk alone; the matching offset header and SOC15 base-address tables are required.
- The runtime paths that choose which of these fields to program are outside this header, mainly in GC 9.4.2 graphics and KFD Aldebaran support code.
- Later chunks must confirm the closing `#endif` for `_gc_9_4_2_SH_MASK_HEADER` and any remaining address-block transitions in the 33,003-line source file.


### chunk_2785e2936131_0002 lines 2463-4873

# Chunk Research: chunk_2785e2936131_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`  
Line range: 2463-4873

## Scope

This chunk is part of an AMD GC 9.4.2 generated register bitfield header. It exports C preprocessor constants for register fields, using paired `__SHIFT` and `_MASK` macros that driver code can use to pack, extract, enable, clear, or test individual MMIO register fields.

The slice contains 2,173 `#define` entries: 1,081 shift definitions and 1,092 mask definitions. It starts in the middle of `CP_INT_STATUS_RING2` mask definitions and ends in the middle of `GCEA_ADDRDEC_MISC_CFG` shift definitions.

## APIs And Entry Points

There are no functions, structs, enums, or executable entry points in this chunk. The public surface is the macro namespace provided by the header guard established earlier in the file.

The major macro groups visible in this range are:

- Command processor interrupt and ECC registers: `CP_ME_F32_INTERRUPT`, `CP_PFP_F32_INTERRUPT`, `CP_CE_F32_INTERRUPT`, `CP_MEC1_F32_INTERRUPT`, `CP_MEC2_F32_INTERRUPT`, `CP_ECC_DMA_FIRST_OCCURRENCE`, `CP_ECC_FIRSTOCCURRENCE`, obsolete ring first-occurrence aliases, `GB_EDC_MODE`, and `CP_MEC{1,2}_F32_INT_DIS`.
- Command processor power, sleep, polling, context, VMID, priority, and program counter registers: `CP_PWR_CNTL`, `CP_MEM_SLP_CNTL`, `CP_PQ_WPTR_POLL_CNTL`, `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_IQ_WAIT_TIME{1,2}`, `CP_RB{0,1}_BASE_HI`, `CP_VMID_RESET`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, ME pipe priority counters, per-pipe priorities, and `CP_*_PRGRM_CNTR_START` / `CP_*_INTR_ROUTINE_START`.
- MEC/CPC interrupt control and status registers: `CP_ME{1,2}_PIPE{0..3}_INT_CNTL`, matching `INT_STATUS` groups, `CP_ME{1,2}_INT_STAT_DEBUG`, `CPC_INT_CNTL`, `CPC_INT_STATUS`, and `CPC_INT_CNTX_ID`.
- `gc_cppdec2` address block: scheduler ring doorbell controls `CP_RB_DOORBELL_CONTROL_SCH_0` through `_7`, doorbell clear fields, CPF/CPG/CPC/DC EDC counters, DSM control registers, CP EDC FUE controls, GFX MQD base/control fields, ring status, UTCL1 status fields, shader debug control, soft reset, and CPC graphics control.
- `gc_cpphqddec` address block: HQD graphics control/status, HPD offsets/status/UTCL1 fields, MQD base and active/VMID state, persistent state, queue and pipe priorities, quantum, packet queue base/read/write pointers, doorbell and PQ controls, IB controls, IQ timer/read pointer, dequeue/offload/semaphore/message registers, HQ scheduler/status/control pairs, EOP buffer controls and pointers, context-save registers, GDS resource state, error bits, AQL control, and explicit PQ write pointer low/high data fields.
- `gc_didtdec` address block: indirect DIDT index/data and auto-increment enable fields.
- `gc_ea_gceadec` address block: GCEA DRAM client-to-group mappings, group-to-VC mappings, lazy scheduling thresholds, CAM controls, page burst settings, priority aging/queuing/fixed/urgency/quantum controls, address normalization base/limit/offset/megabase/megalimit registers, DRAM/GMI hole controls, NP2 channel configuration, and the beginning of address decode bank/misc configuration fields.

## Control Flow

This header chunk has no runtime control flow. The only ordering is textual:

- Each register section is introduced by a `//REGISTER_NAME` comment.
- For most registers, all `__SHIFT` macros for the fields appear first, followed by the corresponding `_MASK` macros.
- `// addressBlock:` comments divide groups of registers into hardware address blocks. This chunk includes `gc_cppdec2`, `gc_cpphqddec`, `gc_didtdec`, and `gc_ea_gceadec`.
- Consumers are expected to combine these constants with register address definitions from companion headers and with standard read/modify/write helpers elsewhere in the AMDGPU driver.

## State And Side Effects

The chunk defines compile-time constants only. Including the header mutates the preprocessor namespace by adding hundreds of register field macros, but it creates no storage, performs no I/O, and has no runtime side effects.

The represented hardware state is broad:

- CP interrupt enable/status and debug state for graphics and compute engines.
- ECC/EDC reporting state, including first-occurrence metadata, EDC mode selection, counters, and disable/control bits.
- Queue, MQD, doorbell, ring-buffer, indirect-buffer, EOP, AQL, context-save, and scheduler fields used for CP/HQD queue management.
- VMID reset, preemption, and status fields.
- Power, memory sleep, soft reset, shader debug, UTCL1, and DSM controls.
- GCEA memory-system arbitration, address normalization, hole handling, channel, bank, and address decode fields.

## Dependencies

This chunk depends on the surrounding header context for the include guard, copyright/license block, and complete generated register namespace. It also depends on companion generated AMDGPU ASIC headers for register offsets and, in normal driver use, on AMDGPU MMIO helper macros that consume register addresses plus these masks and shifts.

The constants are plain integer literals with an `L` suffix for masks. Driver call sites generally use these names directly or through helper macros that shift values into position, apply masks, or decode register reads.

## Risks And Edge Cases

- The requested line range begins after the `CP_INT_STATUS_RING2` `__SHIFT` definitions, so this chunk only contains that register's mask tail. Any complete description of `CP_INT_STATUS_RING2` must be merged with the previous chunk.
- The range ends before the remaining `GCEA_ADDRDEC_MISC_CFG` shifts and masks. This chunk only includes `VCM_EN0`, `VCM_EN1`, `VCM_EN2`, `PCH_MASK_DRAM`, and `PCH_MASK_GMI` shifts for that register.
- Because this is generated hardware-definition data, manual edits are high risk. A wrong bit position or mask can silently misprogram GPU registers.
- Several registers use full-width masks such as `0xFFFFFFFFL`; consumers need correct integer width assumptions when combining these macros with 32-bit register values.
- Similar repeated groups, especially ME1/ME2 pipe interrupt controls, HQD queue fields, and GCEA DRAM/GMI mappings, are easy to confuse by name. The prefix and address-block context are part of the effective API contract.
- Reserved, obsolete, and status-vs-enable fields appear alongside active controls. Driver code should preserve reserved bits according to the hardware programming model and avoid treating obsolete fields as live controls without checking the matching register specification.

## Unresolved Cross-Chunk References

- `CP_INT_STATUS_RING2` starts before line 2463; this chunk only sees its mask definitions.
- `GCEA_ADDRDEC_MISC_CFG` continues after line 4873; its remaining shift and all mask definitions are outside this chunk.
- The header guard opening, file-level metadata, and any address-block context before line 2463 are outside this slice.
- Register offset definitions and higher-level helper macros are in companion AMDGPU generated headers and driver source files, not in this chunk.


### chunk_77da629ac2e2_0003 lines 4874-7291

# Chunk Research: chunk_77da629ac2e2_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 4874-7291

## Scope

This chunk is a generated AMD GC 9.4.2 register bitfield mask header segment. It contains only preprocessor constants, not executable C. The constants describe bit shifts and masks for memory-address decode, graphics cache/error accounting, power/throttle, and GDS/GWS/OA virtual-memory registers.

The requested range starts inside the `GCEA_ADDRDEC_MISC_CFG` macro group: lines 4868-4873 contain the group label and first fields, while this chunk begins at `CH_MASK_DRAM__SHIFT`. The range ends inside `GDS_OA_VMID9`: this chunk includes its two shift macros, while the corresponding mask macros continue at lines 7292-7293.

## APIs and Definitions

The API surface is a large set of `#define` constants consumed by AMDGPU code through `#include "gc/gc_9_4_2_sh_mask.h"`. Each field normally has:

- `<REGISTER>__<FIELD>__SHIFT` giving the bit offset.
- `<REGISTER>__<FIELD>_MASK` giving the field mask, commonly using `L`-suffixed hexadecimal constants.

Major register families visible in this chunk:

- `GCEA_ADDRDEC_MISC_CFG` continuation: DRAM/GMI channel, chip-select, and row-mask fields plus masks for VCM/PCH/channel/CS/RM fields.
- `GCEA_ADDRDECDRAM_HARVEST_ENABLE` and `GCEA_ADDRDECGMI_HARVEST_ENABLE`: force-enable and force-value fields for B3/B4/B5 harvest bits.
- `GCEA_ADDRDEC0`, `GCEA_ADDRDEC1`, and `GCEA_ADDRDEC2`: repeated address decoder templates for primary and secondary chip-select regions. These include base-address registers for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23 and SECCS01/SECCS23, address geometry (`NUM_BANK_GROUPS`, `NUM_RM`, row/column/bank counts, `HI_COL_EN`), bank/row/column selectors, `BANK5`/`CHAN_BIT`, row-mask selectors, and even/odd row-MSB inversion controls.
- Address normalization and masking constants: `GCEA_ADDRNORM_MEGACONTROL_ADDR0/1`, `GCEA_ADDRNORMDRAM_MASKING`, and `GCEA_ADDRNORMGMI_MASKING`. `GCEA_ADDRNORMDRAM_GLOBAL_CNTL` and `GCEA_ADDRNORMGMI_GLOBAL_CNTL` appear as register comments with no field defines in this range.
- GCEA IO arbitration and client mapping: read/write `CLI2GRP_MAP0/1` for CID0-CID31 group assignments, combine-flush timers, group burst limits, age/queue/fixed/urgency priority coefficients, CID urgency masks, and read/write quantization threshold registers.
- GCEA miscellaneous/performance/error fields: `GCEA_MISC`, `GCEA_LATENCY_SAMPLING`, `GCEA_PERFCOUNTER_LO/HI`, `GCEA_PERFCOUNTER0_CFG`, `GCEA_PERFCOUNTER1_CFG`, `GCEA_PERFCOUNTER_RSLT_CNTL`, `GCEA_ERR_STATUS`, `GCEA_MISC2`, `GCEA_DRAM_BANK_ARB`, and `GCEA_ADDRDEC_SELECT`.
- `gc_ea_gceadec2` EDC/DSM fields: `GCEA_EDC_CNT`, `GCEA_EDC_CNT2`, `GCEA_EDC_CNT3`, `GCEA_DSM_CNTL`, `GCEA_DSM_CNTLA`, `GCEA_DSM_CNTL2`, and `GCEA_DSM_CNTL2A`. `GCEA_DSM_CNTLB` and `GCEA_DSM_CNTL2B` are present only as comments in this chunk.
- TCC/XBR/probe controls: `GCEA_TCC_XBR_CREDITS`, `GCEA_TCC_XBR_MAXBURST`, `GCEA_PROBE_CNTL`, and `GCEA_PROBE_MAP`.
- `gc_ea_pwrdec`: `GCEA_CGTT_CLK_CTRL` clock/stall/override fields.
- `gc_gccacdec`: CAC, DIDT, EDC, PCC, power-break, throttle, and indirect-index/data register masks, including `GC_CAC_CTRL_1/2`, `GC_CAC_AGGR_LOWER/UPPER`, `GC_DIDT_CTRL0/1/2`, `GC_DIDT_WEIGHT`, `GC_THROTTLE_CTRL`, `GC_THROTTLE_CTRL1/2`, `GC_EDC_CTRL`, `GC_EDC_CTRL1`, status/overflow/threshold/rolling-power fields, and `GC_CAC_IND_*` / `SE_CAC_IND_*`.
- `gc_gdsdec`: GDS configuration/status, protection-fault, EDC, DSM, OA EDC, and watchdog/CSB fields, including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL`, `GDS_DSM_CNTL2`, and `GDS_WD_GDS_CSB`.
- `gc_gdspdec`: per-VMID GDS resource partition macros. `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE` define base and size fields, `GDS_GWS_VMID0` through `GDS_GWS_VMID15` define GWS base/size fields, and `GDS_OA_VMID0` through the beginning of `GDS_OA_VMID9` define OA masks.

## Control Flow

There is no runtime control flow in this chunk. Including translation units receive preprocessor constants that are later used in register read/modify/write expressions, golden register tables, interrupt/error handling, power management, or KFD setup code outside this file.

The only structural flow is textual:

- Register comment markers divide macro groups.
- `// addressBlock:` markers switch generated register namespaces: visible transitions include `gc_ea_gceadec2`, `gc_ea_pwrdec`, `gc_gccacdec`, `gc_gdsdec`, and `gc_gdspdec`.
- The repeated `GCEA_ADDRDEC0/1/2` sections form a generated template for three equivalent address decoder instances.
- The repeated VMID sections form generated tables of macros rather than C arrays; consumers must spell each register macro or use companion offset macros.

## State and Invariants

No storage is declared. The state represented here is hardware register state encoded as constants. Important invariants:

- Every shift/mask pair must match the hardware bit layout for GC 9.4.2/Aldebaran. A wrong mask can compile cleanly while reading or programming the wrong hardware bits.
- The `GCEA_ADDRDEC0/1/2` groups must remain structurally aligned. The same CS, SECCS, address-mask, address-config, bank/column/RM-select, and row-inversion fields recur with only the decoder index changed.
- The read/write IO priority groups assume four arbitration groups and CIDs 0-31. The map registers pack two-bit group fields; urgency masking packs one bit per CID across all 32 bits.
- The EDC and DSM registers encode many 1-bit or 2-bit counters/controls for separate memories. The naming distinguishes SEC, DED, SED, DSM irritator data, single-write enable, and error-injection delay selection; callers must not interchange these similarly shaped fields.
- `GCEA_PERFCOUNTER_LO` is a full 32-bit low counter, while `GCEA_PERFCOUNTER_HI` splits high counter and compare value into 16-bit halves.
- `GC_THROTTLE_CTRL*`, `GC_DIDT_*`, and `GC_EDC_*` fields model power/throttle behavior. Their masks include enable, override, reset, pattern, threshold, and performance-counter controls.
- GDS VMID base/size registers use consistent base and size masks, while GWS VMID registers pack base in low bits and size at bit 16. OA VMID registers pack mask in low 16 bits and unused bits in the upper half, but the requested range stops before the `GDS_OA_VMID9` masks.

## Dependencies

- This header is protected by the file-level guard defined near the top of the file, outside this chunk.
- The exact register addresses are not in this file. Consumers need the companion `gc_9_4_2_offset.h` macros such as `mm...` names to pair offsets with these bitfield masks.
- Repository search shows the exact GC 9.4.2 offset and mask headers are included by `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c`.
- The field constants depend on AMD hardware register specifications and the generation process that produced the `asic_reg/gc` headers. No generator metadata is present in this chunk.
- Some macro names are shared across ASIC-generation headers, so include ordering and ASIC-specific source files determine which version of a generic name such as `GC_DIDT_CTRL0__DIDT_CTRL_EN_MASK` is visible.

## Risks

- Because these are untyped macros, C compilation usually cannot catch semantically wrong shifts, overlapping masks, stale hardware fields, or use of a mask with the wrong register.
- The requested chunk starts in the middle of `GCEA_ADDRDEC_MISC_CFG`; reviewing only this range misses the comment marker and earlier VCM/PCH shift definitions.
- The requested chunk ends in the middle of `GDS_OA_VMID9`; a per-register consumer needs lines 7292-7293 for `MASK_MASK` and `UNUSED_MASK`.
- Similar repeated names across `GCEA_ADDRDEC0/1/2`, CS01/CS23, primary/secondary CS, read/write priority, and VMID0-15 increase copy/paste risk in consumers and in any regenerated diffs.
- Fields with hardware side effects are present as plain constants: `CLEAR`, `CLEAR_ALL`, reset bits, force-stall/override bits, error-injection enables, block-request bits, fault status bits, and throttle controls. A consumer using these masks in a broad read/modify/write path could unintentionally clear status or change power/error-injection behavior.
- Address decode and normalization masks directly affect memory channel/chip-select/bank/row/column interpretation. Wrong values can corrupt memory routing or make diagnostics misleading.
- The chunk contains comment-only register headings (`GCEA_ADDRNORMDRAM_GLOBAL_CNTL`, `GCEA_ADDRNORMGMI_GLOBAL_CNTL`, `GCEA_DSM_CNTLB`, `GCEA_DSM_CNTL2B`) with no visible fields, so a consumer expecting field macros for those registers must look elsewhere or treat them as no-field registers.
- Generic macro names can collide if multiple ASIC `*_sh_mask.h` files are included into the same translation unit without isolation.

## Unresolved Cross-Chunk References

- Lines before 4874 contain the beginning of `GCEA_ADDRDEC_MISC_CFG`, including the register comment and VCM/PCH shift definitions.
- Lines after 7291 contain the `GDS_OA_VMID9` mask macros and the continuation of `GDS_OA_VMID10` and later OA VMID definitions.
- Register offset macros for all fields in this chunk are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`, not in this mask header chunk.
- The actual write/read sites that use these masks are outside the chunk, primarily in Aldebaran-specific AMDGPU and KFD code, plus any shared macros that operate on `mm...` offset and `__MASK`/`__SHIFT` pairs.
- Hardware reset values, access permissions, write-one-to-clear semantics, and generated-source provenance are not visible in this chunk.


### chunk_69b0ee3af3df_0004 lines 7292-9802

# Chunk Research: chunk_69b0ee3af3df_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 7292-9802

## Scope

This chunk is a generated-style slice of the AMD GC 9.4.2 shader/register mask header. It contains preprocessor constants only: field shift macros named `<REGISTER>__<FIELD>__SHIFT` and field mask macros named `<REGISTER>__<FIELD>_MASK`.

The range contains 2,151 `#define` entries across 358 visible register comment sections. There are no functions, structs, enums, variables, include directives, conditionals, or executable statements in this range.

The chunk starts in the tail of the `GDS_OA_VMID9` field definitions, completes `GDS_OA_VMID10` through `GDS_OA_VMID15`, covers GDS/GWS reset and context-switch counter masks, then enters `addressBlock: gc_gfxdec0`. Most of the chunk describes depth buffer, scan converter, viewport, color buffer, clipping, primitive, and shader processor interpolation/input-control field layouts. It ends at the first `SPI_TMPRING_SIZE` field shift.

## APIs And Data Defined

The exported API is a large macro namespace consumed by AMDGPU code that builds register values for GC 9.4.2 hardware. Each register field normally has a pair:

- `<REGISTER>__<FIELD>__SHIFT`: the bit position used when packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the field in a 32-bit register value.

Major visible groups:

- `GDS_OA_VMID9` tail and `GDS_OA_VMID10` through `GDS_OA_VMID15`: per-VMID ordered-append mask fields with low 16-bit `MASK` and high 16-bit `UNUSED` masks.
- `GDS_GWS_RESET0` and `GDS_GWS_RESET1`: one-bit reset fields for global wave sync resources 0-31 and 32-63, respectively.
- `GDS_GWS_RESOURCE_RESET`: scalar reset command layout with `RESET` at bit 0 and `RESOURCE_ID` in bits 8-15.
- `GDS_COMPUTE_MAX_WAVE_ID`: 12-bit maximum wave-id field.
- `GDS_OA_RESET_MASK` and `GDS_OA_RESET`: reset selection/action fields for ME0 graphics/compute engines and ME1 pipe0-pipe3.
- `GDS_ENHANCE`, `GDS_OA_CGPG_RESTORE`, `GDS_CS_CTXSW_STATUS`, and `GDS_GFX_CTXSW_STATUS`: GDS enhancement, clock/power restore, and context-switch status bitfields.
- Repeated GDS context-switch counters: `GDS_CS_CTXSW_CNT0-3`, `GDS_VS_CTXSW_CNT0-3`, `GDS_GS_CTXSW_CNT0-3`, and `GDS_PS0_CTXSW_CNT0-3` through `GDS_PS7_CTXSW_CNT0-3`, each exposing 32-bit counter masks.
- `addressBlock: gc_gfxdec0` begins at line 7762 and defines graphics pipeline field layouts.
- DB/depth-buffer state: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, HTILE bases, depth/stencil read/write bases, `DB_DFSM_CONTROL`, `DB_Z_INFO`, `DB_Z_INFO2`, `DB_STENCIL_INFO`, `DB_STENCIL_INFO2`, depth/stencil clear, bounds, size, and stencil operation/reference masks.
- PA/SC raster and scissor state: screen/window/generic/viewport scissor registers, clip rectangles 0-3, edge rule, hardware screen offset, viewport Z min/max 0-15, raster config, raster config 1, screen extent, tile steering override, vertical/horizontal grid registers, and viewport scale/offset registers 0-15.
- CB/color-buffer state: target and shader masks, blend constants, and DCC control fields.
- CP context identity/perf registers: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- VGT primitive reset index: full 32-bit `RESET_INDX`.
- PA/CL clip state: user clip plane components `PA_CL_UCP_0_X` through `PA_CL_UCP_5_W` and `PA_CL_PROG_NEAR_CLIP_Z`.
- SPI shader-input state: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, and the start of `SPI_TMPRING_SIZE`.

The `SPI_PS_INPUT_CNTL_n` blocks are repetitive but not completely identical. Entries 0-19 expose additional `CYL_WRAP`, `PT_SPRITE_TEX`, and `PT_SPRITE_TEX_ATTR1` fields. Entries 20-31 omit those fields and retain the common offset/default/flat-shade/duplicate/FP16/default-attr/valid-bit layout.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor does not branch in this range.

The only control-like structure is generated ordering:

1. Finish per-VMID GDS ordered-append masks.
2. Define GDS/GWS reset, status, enhancement, restore, and context-switch counter fields.
3. Switch to `gc_gfxdec0` graphics decode register fields.
4. Define DB, PA/SC, CB, CP, VGT, PA/CL, and SPI field layouts in hardware register-map order.
5. Stop after the first `SPI_TMPRING_SIZE` shift macro, leaving the rest of that register for the next chunk.

Runtime sequencing, polling, locking, and register programming decisions live in consumers that include this header with the matching offset header and register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware registers, write hardware registers, mutate driver objects, or synchronize with locks.

The macros indirectly affect hardware state when included code uses them to pack or mask MMIO register values. Errors in this chunk would alter:

- GDS ordered append and GWS resource reset behavior, including per-resource reset targeting.
- Context-switch status/counter interpretation for compute, graphics, vertex, geometry, and pixel shader paths.
- Depth/stencil buffer control, compression, clear, read/write base, bounds, format, and override behavior.
- Scissor, viewport, rasterization mapping, tile steering, clip rectangle, edge rule, screen offset, and viewport transform state.
- Color-buffer write masks, shader masks, blend constants, and DCC compression-control behavior.
- Command processor identity/performance context field extraction.
- Shader input interpolation, default values, point-sprite/cylindrical-wrap attributes, pixel shader input enables/addresses, barycentric control, and vertex shader export count.

The state invariant is that every shift and mask must match the GC 9.4.2 hardware register database and must stay synchronized with the companion register offset header.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard and license are outside this chunk but enclose these macros in `_gc_9_4_2_SH_MASK_HEADER`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h` is the expected companion offset header. Offset macros identify where a register lives; this chunk defines how to pack and unpack fields inside the register.
- Direct include users found in the AMD GPU subtree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.
- AMD register helper macros and functions in the wider driver typically combine these `__SHIFT`/`_MASK` constants with read/modify/write operations. Those helpers are not defined in this chunk.
- Similar macro names exist in other ASIC-family mask headers, such as older `gca/gfx_*_sh_mask.h` and newer `gc/gc_10_3_0_sh_mask.h`, but those are parallel hardware definitions rather than dependencies of this chunk.
- The authoritative source for the numeric values is the external AMD hardware register database or generated header pipeline; this file does not include provenance metadata for individual fields.

## Risks And Invariants

- Boundary risk: line 7292 begins with `GDS_OA_VMID9__MASK_MASK` and `GDS_OA_VMID9__UNUSED_MASK`; the matching `GDS_OA_VMID9` section comment and `__SHIFT` definitions are immediately before this chunk.
- Boundary risk: line 9802 defines only `SPI_TMPRING_SIZE__WAVES__SHIFT`; its remaining shift and mask macros continue after this chunk.
- Macro-pair invariant: each complete field should have both a shift and mask definition. Most complete sections in this range follow that pattern, but chunk boundaries intentionally split `GDS_OA_VMID9` and `SPI_TMPRING_SIZE`.
- Repetition risk: many blocks differ only by numeric suffixes, especially `GDS_PS{0..7}_CTXSW_CNT{0..3}`, viewport/scissor registers 0-15, clip-plane components, and `SPI_PS_INPUT_CNTL_0-31`. Generated or manual copy errors can be hard to see because most values follow regular bit-position patterns.
- Register-family risk: the macros are globally visible after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit can produce redefinition conflicts or hide that code is using field definitions for the wrong hardware generation.
- Hardware-programming risk: wrong DB, PA/SC, CB, or SPI masks can cause writes to reserved bits or incorrect field packing. Effects could include broken depth/stencil tests, invalid compression behavior, wrong viewport/scissor clipping, bad render-backend mapping, missing color writes, or incorrect shader interpolation.
- GDS/GWS risk: reset and resource-id fields are low-level controls. Incorrect masks could reset the wrong resource or fail to reset a resource, which may affect compute/graphics synchronization.
- Synchronization risk: these mask definitions must agree with `gc_9_4_2_offset.h`, packet/register access code, and any tables that select GC 9.4.2 registers. A correct mask applied to the wrong offset is still a hardware programming bug.
- Reserved/unused field risk: fields named `UNUSED` appear in the GDS OA VMID masks. Consumers should preserve reserved bits according to hardware requirements; this chunk does not state whether unused bits must be written as zero, preserved, or ignored.

## Unresolved Cross-Chunk References

- The beginning of the `GDS_OA_VMID9` section is before line 7292; this chunk sees only the mask macros for that register.
- Earlier chunks contain the file prologue, include guard opening, prior address blocks, and the `GDS_OA_VMID0-8` definitions that establish the repeated per-VMID pattern.
- Later chunks contain the rest of `SPI_TMPRING_SIZE`, subsequent SPI/SQ/TA/TCP/TCC or other GC register blocks, and the final `#endif`.
- Register offsets for every field in this chunk are outside this file and must be resolved from the matching GC 9.4.2 offset header.
- Runtime behavior for these fields is unresolved from this header alone; it depends on consumer code paths in AMDGPU/KFD and on hardware documentation for legal values, write-one-to-clear behavior, reset sequencing, polling requirements, and reserved-bit handling.


### chunk_4207d829a486_0005 lines 9803-12229

# Chunk Research: chunk_4207d829a486_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 9803-12229

## Scope

This chunk is a generated AMD GC 9.4.2 shader-engine register mask header segment. It contains C preprocessor constants only: no functions, structs, executable statements, runtime branches, or direct MMIO access. The visible API is a dense set of `#define` symbols that describe bit shifts and bit masks for SPI export state, SX blend state, color/depth buffer controls, primitive assembly, clipping/setup/rasterization controls, VGT geometry/tessellation/streamout state, antialias sample locations, binning/conservative-raster controls, and the beginning of repeated color-buffer target descriptors.

The range starts at line 9803 in the middle of `SPI_TMPRING_SIZE`: `SPI_TMPRING_SIZE__WAVES__SHIFT` and the register comment are immediately before this chunk, while `WAVESIZE__SHIFT` and both masks are visible here. It ends at line 12229 in the middle of `CB_COLOR5_INFO`: the first two late optimization masks are visible, while the final `FMASK_COMPRESSION_DISABLE`, `FMASK_COMPRESS_1FRAG_ONLY`, `DCC_ENABLE`, and `CMASK_ADDR_TYPE` masks plus the following `CB_COLOR5_ATTRIB` block are outside the requested range.

Within these 2,427 lines, there are 2,169 `#define` macros: 1,086 `__SHIFT` macros and 1,083 `_MASK` macros. The imbalance is caused by the partial boundary registers and by the range ending before all `CB_COLOR5_INFO` masks are emitted.

## APIs And Register Families

The exported API is the generated macro namespace consumed by AMDGPU register programming code. Each field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT` for the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Major visible families:

- SPI pixel-shader export and temporary-ring fields. `SPI_TMPRING_SIZE` contributes temporary-ring wave sizing; `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT` expose position, depth, and color export formats for position exports and up to eight color exports.
- SX and CB blend/output state. `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT` define per-render-target downconvert, epsilon, optimization-disable, source/destination optimization, and blend combine fields. `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` define color/alpha blend factors, blend functions, separate-alpha enable, and enable flags for eight render targets. `CB_COLOR_CONTROL` contributes global color-buffer mode, degamma, and ROP3 fields.
- Color/depth shader interaction. `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, and `DB_PRELOAD_CONTROL` expose depth/stencil enable and compare fields, EQAA sample controls, depth export and shader ordering controls, HTILE metadata properties, stencil/depth result compare state, and preload window fields.
- Clip/setup/rasterization state. `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_CL_OBJPRIM_ID_CNTL`, `PA_CL_NGG_CNTL`, and guard-band adjustment registers describe clipping, viewport transform enables, VS output counts, NaN/Inf handling, object/primitive ID behavior, and NGG clipping controls. `PA_SU_SC_MODE_CNTL`, `PA_SU_LINE_STIPPLE_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, `PA_SU_LINE_CNTL`, `PA_SU_POLY_OFFSET_*`, `PA_SU_VTX_CNTL`, `PA_SU_PRIM_FILTER_CNTL`, `PA_SU_SMALL_PRIM_FILTER_CNTL`, and `PA_SU_OVER_RASTERIZATION_CNTL` define culling, polygon mode, stipple, point/line dimensions, polygon offsets, vertex quantization, primitive filtering, and over-rasterization behavior.
- VGT primitive, tessellation, geometry, DMA, and streamout state. This chunk includes `VGT_DRAW_INITIATOR`, DMA address/size/index/event controls, `VGT_OUTPUT_PATH_CNTL`, tessellation controls such as `VGT_HOS_*`, grouped primitive controls, `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, GS/ES/VS ring offsets and item sizes, primitive ID controls, instance and draw-payload controls, `IA_MULTI_VGT_PARAM_BC`, `VGT_TESS_DISTRIBUTION`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, streamout buffer size/stride/offset/config registers, and `VGT_DISPATCH_DRAW_INDEX`.
- Scan converter and antialias controls. `PA_SC_MODE_CNTL_0/1`, `PA_SC_LINE_STIPPLE`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*`, `PA_SC_AA_MASK_*`, `PA_SC_SHADER_CONTROL`, `PA_SC_BINNER_CNTL_0/1`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, and `PA_SC_NGG_MODE_CNTL` define viewport/scissor behavior, walk order, line rasterization, MSAA sample positions and masks, shader export controls, binning, conservative rasterization, and NGG mode fields.
- Repeated color-buffer target descriptors. Complete descriptor blocks are visible for `CB_COLOR0` through `CB_COLOR4`, and a partial block is visible for `CB_COLOR5`. Each complete target block includes base address and extension, `ATTRIB2`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base and extension, clear words, and DCC base and extension. The partial `CB_COLOR5` block includes base, base extension, `ATTRIB2`, `VIEW`, and most of `INFO`.
- Simple full-width payload or scalar registers. Several registers are represented by a single full-width field, including `VGT_IMMED_DATA`, `VGT_EVENT_ADDRESS_REG`, point/line/tessellation scalar values, streamout sizes and offsets, guard-band adjustments, and color-buffer base/metadata/clear-word registers.

## Control Flow

There is no runtime control flow. The file's effective flow is declarative:

1. A comment names a hardware register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the bit ranges.
4. Repeated hardware instances are represented by repeated macro families, such as MRT0-7 blend blocks, AA sample-location quadrants, streamout buffers 0-3, and color targets 0-5.

The source ordering still carries maintenance value: output/blend state appears first, then depth/color controls, then PA/VGT geometry and rasterization state, then antialiasing/binning state, and finally repeated color-target descriptors. Consumers do not execute this order, but preprocessor names are global within a translation unit, so duplicate, missing, or incorrect macros would affect every driver path that includes this header.

## State

This header does not own mutable runtime state. It encodes compile-time knowledge about hardware register layouts.

Important encoded state includes:

- Pixel export formats and shader temporary-ring sizing, including per-position, Z, and color export format fields.
- Per-MRT color output state: downconversion, blend optimization epsilon/control, source/destination blend optimization, blend factors, blend combine functions, separate alpha, and blend enables.
- Depth/stencil and shader depth-export behavior: Z/stencil enables, compare functions, depth bounds, color writes on depth pass/fail, EQAA controls, coverage/mask/depth export, conservative Z export, POPS overlap sample count, and HTILE metadata layout fields.
- Pipeline assembly and rasterization state: culling, face orientation, polygon modes, viewport transform enables, clipping controls, point and line sizes, stipple controls, polygon offsets, primitive filtering, stereo controls, conservative rasterization, binning, sample masks, and sample locations.
- VGT geometry/tessellation/streamout state: draw initiator fields, primitive types, GS mode and on-chip control, ring offsets and item sizes, tessellation distribution and factors, shader-stage enable topology, LS/HS patch configuration, DMA/index controls, streamout buffer properties, and draw/instance identifiers.
- Color-target memory and compression layout: base addresses, 256-byte base extensions, mip dimensions, slice/mip view selection, color format and component semantics, DCC/CMASK/FMASK enable and addressing fields, sample/fragment counts, swizzle modes, resource type, RB/pipe alignment flags, DCC compression control, metadata bases, and clear values.

Because these are preprocessor definitions, an incorrect shift or mask silently changes how callers pack, clear, or test hardware register fields. The most sensitive state in this chunk is the repeated CB target layout, blend/depth controls, DCC/CMASK/FMASK address fields, and VGT/PA mode fields that alter primitive topology, culling, clipping, or rasterization.

## Dependencies

This chunk depends on generated-header context outside the requested lines:

- The include guard, provenance comments, register offset declarations, and earlier mask families are outside this chunk.
- Numeric register addresses are not defined here; companion generated offset headers for GC 9.4.2 are required to map these masks to actual MMIO or context-register addresses.
- Consumers need AMDGPU register access helpers and field-packing conventions, such as code that combines a value with `FIELD << SHIFT` and `MASK`, to apply these constants.
- Hardware semantics are not encoded here. Reset values, legal enum values, access permissions, packet/context ownership, write-one-to-clear behavior, reserved-bit rules, and ASIC-specific restrictions must come from hardware documentation or driver code.
- The repeated MRT, streamout, sample-location, and color-target families depend on external code selecting the correct instance number and programming related registers consistently.

## Risks And Edge Cases

- The chunk starts inside `SPI_TMPRING_SIZE`. Line 9803 has `WAVESIZE__SHIFT`, but `SPI_TMPRING_SIZE__WAVES__SHIFT` and the register comment are in the previous chunk. A merged report must join this boundary before treating `SPI_TMPRING_SIZE` as complete.
- The chunk ends inside `CB_COLOR5_INFO`. Lines 12202-12229 include all shifts and masks only through `BLEND_OPT_DISCARD_PIXEL`; remaining masks for FMASK compression, DCC enable, and CMASK address type are in the next chunk.
- Repeated register families are similar but not interchangeable. `CB_COLOR0` through `CB_COLOR4` are complete here, while `CB_COLOR5` is partial; blindly generating per-target tables from this chunk alone would under-report target 5 and omit targets 6-7.
- Field widths differ even when names repeat. Many base registers are full 32-bit `BASE_256B` fields, extension registers are 8-bit, view fields split slice and mip fields, and INFO/ATTRIB/DCC fields mix single-bit flags with multi-bit enums. Manual assumptions about uniform widths are unsafe.
- Several fields manipulate compression, metadata, alignment, and swizzle state (`DCC_ENABLE`, `CMASK_ADDR_TYPE`, `COLOR_SW_MODE`, `FMASK_SW_MODE`, `RB_ALIGNED`, `PIPE_ALIGNED`, DCC block sizes). Incorrect use can corrupt render-target interpretation or metadata layout.
- Reserved or opaque fields appear in control registers, such as reserved bits in `VGT_DRAW_INITIATOR`, `PA_SC_MODE_CNTL_1`, and other pipeline controls. The masks make these bits addressable, but driver code should not assign semantics without another source.
- Geometry and raster controls have high behavioral impact. Incorrect `VGT_SHADER_STAGES_EN`, `VGT_GS_MODE`, `VGT_TF_PARAM`, clip/cull/raster mode, sample-location, or conservative-raster masks can alter topology, visibility, interpolation, or sample coverage.
- The macro values use `L`-suffixed integer literals. Callers combining them with wider address or register value types should preserve unsigned width expectations and avoid sign-extension mistakes around high-bit masks such as `0x80000000L` and `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- Previous chunk: the `SPI_TMPRING_SIZE` comment and `SPI_TMPRING_SIZE__WAVES__SHIFT` at lines 9801-9802, plus earlier SPI barycentric state ending immediately before this range.
- Previous chunks: include guard, generated-file metadata, register offset companions, and earlier shader/pipeline mask definitions that provide context for the SPI and SX state visible here.
- Next chunk: the remaining `CB_COLOR5_INFO` masks after line 12229, the rest of the `CB_COLOR5` descriptor block, and later `CB_COLOR6`/`CB_COLOR7` or additional color-buffer families if present.
- Other generated headers: GC 9.4.2 offset and base-index headers are required to use these field masks against actual register addresses.
- Driver call sites: the AMDGPU code that decides legal values, programs related registers together, and handles ASIC-specific differences is outside this chunk, so this report cannot confirm which fields are active in each runtime path.


### chunk_d37a8a48a9e3_0006 lines 12230-14842

# Chunk Research: chunk_d37a8a48a9e3_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`  
Line range: 12230-14842

## Scope

This chunk is a generated-style AMD GC 9.4.2 register bitfield header segment. It contains only preprocessor constants: `*_SHIFT` values and `*_MASK` values for hardware registers. There are no functions, structs, enums, includes, conditionals, or executable control-flow constructs in this line range.

The chunk starts in the middle of the `CB_COLOR5_INFO` register definition, continues through color-buffer slot 5/6/7 field masks, then covers several address blocks: `gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, and the beginning of `gc_padec`.

## APIs And Exported Surface

The public API surface is the macro namespace consumed by AMDGPU register programming code. Each register field is exposed through paired constants:

- `REGISTER__FIELD__SHIFT`: bit offset to use when placing or extracting a field.
- `REGISTER__FIELD_MASK`: bit mask covering the field in the 32-bit register word.

Visible register families include:

- Color-buffer render target macros for `CB_COLOR5_*`, `CB_COLOR6_*`, and `CB_COLOR7_*`. These define base addresses, extended base bits, dimensions/views, surface format and number type fields, DCC controls, CMASK/FMASK base fields, fast-clear words, and DCC base fields.
- `gc_gfxudec` command-processor/user-data style registers. This includes EOP done/fence address and data fields, streamout and primitive/stat counter fields, scratch registers, append and atomic pre-operation fields, GDS atomic pre-operation fields, semaphore/wait timer fields, CP coherent-operation fields, CP DMA ME/PFP command/address fields, IB/CE command buffer address and size fields, EOP control fields, completion status fields, metadata and indirect draw/dispatch addresses, index buffer fields, GDS backup fields, sample status, ME coherent-operation fields, thread trace and cache controls, depth/DB counters, GDS read/write/atomic/OA fields, and SPI configuration/wave-limit fields.
- `gc_grbmdec` GRBM fields for global graphics control, skew, status, power, soft reset, clock enable, wait-idle clocks, read/write error reporting, interrupt/trap reporting, chip revision, queue/VMID/ME/pipe selection, IH credit, UTCL2 invalidation ranges, fence ranges, scratch registers, and async VF programming violation data.
- `gc_hypdec` hypervisor and virtualization-visible fields for CP/RLC microcode address/data registers, GRBM save/restore select/data registers, CAM index/data, RLC GPU IOV virtual-function enable/config/timer/doorbell/mask/semaphore/scheduler/interrupt/status/ucode/scratch/F32/SDMA state registers.
- The beginning of `gc_padec` VGT/IA/WD front-end fields, including VGT vector eject, DMA FIFO depths, draw-init FIFO depth, last-copy state, VGT cache invalidation controls, streamout delay, FIFO depths, GS vertex reuse, MC latency control, IA busy status, VGT busy status, and the first `WD_CNTL_STATUS` shift fields.

## Control Flow

There is no runtime control flow in this chunk. The compile-time flow is purely textual macro availability after preprocessing. Downstream C code includes this header and combines the masks/shifts with register offsets from companion headers to encode register writes and decode register reads.

The organization is sequential by hardware address block and then by register. The visible transitions are:

- The chunk begins inside the preceding color-buffer block.
- `gc_gfxudec` starts at line 12540.
- `gc_grbmdec` starts at line 13842.
- `gc_hypdec` starts at line 14267.
- `gc_padec` starts at line 14729 and continues beyond this chunk.

## State Model

This header does not allocate or mutate software state. The state represented by the macros is GPU hardware state:

- Render-target slot state for color buffer slots 5-7, including base addresses, tiling/swizzle modes, format interpretation, DCC compression controls, clear values, and metadata addresses.
- Command-processor state for fences, streamout accounting, statistics collection, DMA/coherency operations, indirect buffer addresses, metadata, indirect dispatch/draw addresses, and synchronization primitives.
- GRBM global state for graphics block busy reporting, power/clock/reset control, error/trap reporting, queue selection, interrupt credits, and address invalidation windows.
- Hypervisor/IOV state for microcode access, virtual-function enablement, scheduler state, doorbell state, interrupt state, SDMA preempt/save/restore status, and VM busy bitmaps.
- Front-end pipeline state for VGT/IA/WD FIFO depths, cache invalidation, streamout delay, primitive/eject controls, and busy indicators.

Most fields are full-width data/address fields or small control fields in 32-bit registers. Several address-low fields begin at bit 2 and use `0xFFFFFFFC`, implying 4-byte alignment. Extended base registers commonly expose an 8-bit high portion with `0x000000FF`.

## Dependencies

The constants depend on the hardware register naming and bit layout for AMD GC 9.4.2. Correct use normally requires companion generated headers that provide register addresses, plus AMDGPU helper macros or inline code that shift, mask, write, and read register fields.

The chunk has no local include dependencies, but it is semantically coupled to:

- Earlier and later sections of `gc_9_4_2_sh_mask.h`, because some register families begin before this chunk or continue after it.
- Address-definition headers for the same ASIC/IP block, likely the matching `gc_9_4_2_offset.h` or similarly named generated files.
- AMDGPU driver code that programs CB, CP, GRBM, RLC, VGT, IA, WD, GDS, DB, SQ/SQC, and SPI registers using these exact macro names.

## Risks And Correctness Concerns

- Manual edits are high risk. A wrong mask or shift compiles cleanly but can silently program the wrong hardware bits.
- The chunk starts and ends mid-register-family. A consumer reviewing only this chunk would miss the complete definitions for `CB_COLOR5_INFO` and `GC_USER_PRIM_CONFIG`/nearby `gc_padec` registers.
- Many fields are duplicated by pattern across indexed registers, such as `CB_COLOR6_*` and `CB_COLOR7_*` or SDMA status registers. Copy/paste or generator drift in one slot can affect only a subset of render targets or engines and be hard to diagnose.
- Some fields are marked reserved or obsolete but still have masks. Downstream code should avoid treating those as stable programmable features unless other AMDGPU code or hardware documentation confirms their use.
- Address fields split low/high portions and sometimes omit low alignment bits. Incorrect composition across low/high macros can produce truncated or misaligned GPU addresses.
- Virtualization and hypervisor fields in `gc_hypdec` touch VF scheduling, doorbells, reset, RLC response, SDMA preempt/save/restore, and interrupt controls. Misuse can affect SR-IOV isolation or recovery behavior.
- Busy/status fields are snapshots of hardware state. Polling code that consumes these masks needs ordering, timeout, and reset/error handling outside this header.

## Unresolved Cross-Chunk References

- `CB_COLOR5_INFO` begins before line 12230. This chunk only includes the tail masks from `NUMBER_TYPE_MASK` through `CMASK_ADDR_TYPE_MASK`; the corresponding register comment and `*_SHIFT` definitions are in the previous chunk.
- The larger color-buffer sequence began before this chunk with earlier `CB_COLOR*` slots and may establish the pattern for slots 0-4. This chunk only completes slots 5-7.
- `gc_gfxudec` starts in this chunk, but its semantic consumers and register address constants are outside this file or outside this chunk.
- `gc_padec` continues after line 14842. This chunk ends after the `WD_CNTL_STATUS__WD_ADC_BUSY__SHIFT` macro, before the visible `WD_CNTL_STATUS` masks and following `CC_GC_PRIM_CONFIG`/`GC_USER_PRIM_CONFIG` definitions.
- Any final per-file report must merge this with adjacent chunks to describe the full header guard, generation provenance if present, complete address-block ordering, and complete macro coverage.


### chunk_15a468d8eb3a_0007 lines 14843-17362

# Chunk Research: chunk_15a468d8eb3a_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 14843-17362

## Scope

This chunk is a middle slice of the AMDGPU GC 9.4.2 shader-mask header. It contains preprocessor constants for register field shifts and masks, not executable code. The requested range starts after the `WD_CNTL_STATUS` shift definitions and includes the corresponding masks, then covers graphics configuration, primitive assembly, scan converter, UTCL1, binner, performance counter data, and performance counter select registers. It ends after the `DB_PERFCOUNTER0_SELECT` shift definitions but before that register's mask definitions.

The slice contains 2,143 `#define` entries across 372 register-like groups. Of those, 1,072 are `__SHIFT` constants and 1,071 are `_MASK` constants. The off-by-one count is explained by the chunk boundaries: `WD_CNTL_STATUS` contributes only masks at the beginning, while `DB_PERFCOUNTER0_SELECT` contributes only shifts at the end.

## APIs And Data Defined

The exported interface is a large set of C preprocessor names following the generated AMD register header pattern:

- `REGISTER__FIELD__SHIFT` gives the field's least-significant bit position.
- `REGISTER__FIELD_MASK` gives the already-shifted bit mask used to isolate or construct that field.
- Register group comments, such as `//PA_SC_ENHANCE` and `//SQ_PERFCOUNTER_CTRL`, identify the register whose field constants follow.
- Address-block comments divide the chunk into `gc_perfddec` data-counter definitions at line 15457 and `gc_perfsdec` select/control definitions at line 16045.

The early graphics and pipeline groups include `CC_GC_PRIM_CONFIG`, `GC_USER_PRIM_CONFIG`, `WD_QOS`, `WD_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `VGT_*_MAX_WAVE_ID`, `GFX_PIPE_CONTROL`, shader-array inactive CU fields, `VGT_DMA_*`, `WD_BUF_RESOURCE_*`, and `PA_CL_*`/`PA_SU_*` status or enhancement registers.

The PA/SC section defines scan-converter and binner controls: FIFO depth and size fields, trap-screen write-lock bits, forced EOV counters, four `PA_SC_BINNER_EVENT_CNTL_*` registers, binner timeout and performance control registers, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, DSM control, tile steering override, sideband request delays, and PA UTCL1 control registers.

The `gc_perfddec` block provides low/high counter data masks for command processor, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI performance counters. These are mostly full-width masks such as `*_PERFCOUNTER*_LO__PERFCOUNTER_*_MASK` and `*_HI__PERFCOUNTER_*_MASK`, plus latency stats data fields.

The `gc_perfsdec` block provides performance counter selection and control fields. Common shapes include counter/event selectors (`PERF_SEL`, `CNTR_SEL0`, `CNTR_SEL1`, `CNTR_SEL2`, `CNTR_SEL3`), sampling or counter modes (`SPM_MODE`, `CNTR_MODE*`, `PERF_MODE*`), and block-specific filters. Examples include CP perfmon and draw-window registers, GRBM global and per-SE counter selection, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB select registers, `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`, `SPI_PERFCOUNTER_BINS`, `CB_PERFCOUNTER_FILTER`, and the start of `DB_PERFCOUNTER0_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion control is handled by the C preprocessor in consumers of this header. Driver code that includes this file can use the constants to build register values, extract register fields, program performance counter selectors, or test status bits.

The implicit data flow is mechanical:

1. A consumer chooses a register field macro pair.
2. Values are shifted by the `__SHIFT` amount and masked with the matching `_MASK`.
3. The resulting register word is read from or written to hardware through AMDGPU register access helpers defined elsewhere.

Because this file is only a generated constant map, all sequencing, register programming order, locking, firmware interaction, and validation live in other AMDGPU driver sources.

## State And Data Effects

The chunk itself mutates no C or driver state. Its effect is compile-time symbol definition. Once included, these macros influence hardware-visible state indirectly when other code writes GC 9.4.2 registers.

The constants describe several categories of hardware state:

- Primitive, wave, shader-array, and DMA configuration fields, including inactive IA/VGT/PA/CU masks and VGT DMA grouping or switching bits.
- UTCL1 status and control fields for WD, IA, and PA clients, including XNACK redo timer, VMID reset mode, drop/bypass/invalidate controls, and fault/retry/PRT status IDs.
- PA/SC rasterization and binning state, including clip/scissor behavior, EOV and streamout events, FIFO sizing, tile steering, DSM, sideband delays, and binner event/perf controls.
- Performance monitoring state across many graphics blocks, including counter data registers, event selectors, counter modes, shader/SE masks, SIMD/SQC filters, CB operation/format/MRT/sample filters, and SQ stage enable bits.

Correctness depends on each `__SHIFT` and `_MASK` matching the same field width and bit position. In this chunk, most fields are normal paired constants; boundary-split groups rely on adjacent chunks for the missing half.

## Dependencies

This header chunk depends on the surrounding generated AMD register-header ecosystem:

- Register address definitions for the same GC 9.4.2 registers are expected in related `*_offset.h` headers, not in this chunk.
- Consumers normally use helper macros or inline code from AMDGPU/DRM sources to apply masks and shifts when reading or writing registers.
- The semantic meaning of event selector values is not present here; these macros only provide bit positions and masks for selector fields.
- The file's include guards, generation provenance, and any earlier/later register groups are outside this range.

No C types, functions, structs, enums, or inline helpers are defined here. The only C language dependency is preprocessor macro expansion of integer literals with an `L` suffix.

## Risks And Edge Cases

- The range is not a syntactically complete logical section. It starts at `WD_CNTL_STATUS` masks after the shifts on lines 14839-14842 and ends before `DB_PERFCOUNTER0_SELECT` masks on lines 17363-17367.
- Manual edits are high risk because these constants mirror hardware register layouts. A single wrong bit position or mask can silently misprogram hardware or decode status incorrectly.
- Some names include doubled "mask" wording, such as fields named `*_MASK` producing macros like `SQ_PERFCOUNTER_MASK__SH0_MASK_MASK`. This is expected from the generator and should not be normalized by hand.
- Reserved and hardware-use-only fields are exposed alongside ordinary fields. Driver code must preserve reserved bits according to the register programming rules, which are not included in this header slice.
- The performance counter blocks repeat similar field layouts with small width differences. For example CB select fields use `0x000001FFL`/`0x0007FC00L` selector masks, while many TCP/TCC/TCA/GDS-style counters use 10-bit selector masks. Copying a pattern between blocks without checking the generated constants can introduce subtle counter programming bugs.
- Boundary-spanning register groups can confuse automated analysis that expects every comment group to have balanced shift/mask pairs inside a single chunk.

## Unresolved Cross-Chunk References

- The `WD_CNTL_STATUS` group begins before this chunk with `WD_BUSY`, `WD_SPL_DMA_BUSY`, `WD_SPL_DI_BUSY`, and `WD_ADC_BUSY` shift definitions.
- The `DB_PERFCOUNTER0_SELECT` group continues after this chunk with its `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` mask definitions, followed by additional DB performance counter select groups.
- Include guards, file-level comments, generation metadata, and any top-level conditional structure are outside this range.
- Register offsets and address-space definitions for these mask names are not visible here and must be read from the matching GC 9.4.2 offset headers.
- Actual users of these macros, including AMDGPU performance counter setup, register read/write paths, and any SOC-specific workarounds, are outside this header chunk.


### chunk_1dfbe712ec10_0008 lines 17363-19708

# Chunk Research: chunk_1dfbe712ec10_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 17363-19708

## Scope

This chunk is a middle slice of the generated GC 9.4.2 shift/mask header for AMDGPU. It is data-only C preprocessor content: 2,182 visible `#define` lines, with 1,095 `__SHIFT` macros and 1,089 `_MASK` macros. The line range starts inside the `DB_PERFCOUNTER0_SELECT` definition, after its shift macros, and ends inside the `CGTT_SX_CLK_CTRL4` definition, before its mask macros.

The visible blocks cover depth-buffer performance counter selectors, RLC streaming performance monitor controls, RLC perf counter and GPU IOV perf counter controls, RMI performance counter controls, and the beginning of the `gc_pwrdec` address block. The `gc_pwrdec` portion defines clock/power gating test/status fields for shader/CU sub-blocks, TCC disable bitmaps, per-CU SP/LDS/SQ/TA/SQC/TCPI controls for CU0-CU15, graphics clock gating controls for SPI/PC/BCI/PA/SC/SQG/SX, and SQ clock/power throttle controls.

## APIs And Data Defined

- The API surface is preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros give the bit position of a hardware register field. Mask macros give the bitmask of that field in a 32-bit register value.
- These macros are intended to be paired with same-named register offset macros in `gc_9_4_2_offset.h` and with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, `SOC15_REG_FIELD`, and `SOC15_REG_OFFSET`.
- `DB_PERFCOUNTER*_SELECT` and `DB_PERFCOUNTER*_SELECT1` expose depth-buffer performance counter event selection, counter mode, and perf mode fields. The chunk begins with only the mask half of `DB_PERFCOUNTER0_SELECT`, then includes complete DB counter selector definitions for counters 0 select1, 1, 1 select1, 2, and 3.
- `RLC_SPM_*` defines streaming performance monitor configuration fields: ring mode, sample interval, ring base low/high, ring size, segment size, SE/global mux select address/data, ring read pointer, segment threshold, per-block sample delays, maximum sample delay, and core1 segment sizing for SE4-SE7.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*_SELECT`, and `RLC_GPU_IOV_PERF_CNT_*` define RLC perfmon clock/state/select fields plus virtual-function/counter-id address selectors and narrow data fields for GPU IOV performance counters.
- `RMI_PERFCOUNTER*` and `RMI_PERF_COUNTER_CNTL` define RMI perf event selectors and control fields including transaction/event/TC enable selectors, event-window masks, CID/VMID, burst threshold, soft reset, and SPM selection.
- `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, and `CGTS_RD_REG` describe clock-gating test/status sequencing and readback fields. The related `CGTS_TCC_DISABLE*` and `CGTS_USER_TCC_DISABLE*` macros expose high-half TCC disable bitmaps.
- The repeated `CGTS_CU<n>_*_CTRL_REG` macros define per-CU control bits for SP0, LDS/SQ, TA/SQC, SP1, and TCPI paths. Common fields include status value bits, override bits, busy override fields, light-sleep override bits, and SIMD-busy override bits.
- `CGTT_*_CLK_CTRL`, `SQ_*_CLK_CTRL`, and `SQ_POWER_THROTTLE*` describe graphics clock gating delays, stall overrides, soft clock overrides, force-CU-on bitmaps, and SQ power throttle parameters.

## Control Flow

There is no runtime control flow in this header chunk. It has no functions, branches, loops, inline helpers, structs, or storage definitions.

Downstream control flow is indirect:

1. GC 9.4.2 code includes `gc/gc_9_4_2_offset.h` and this `gc/gc_9_4_2_sh_mask.h` header.
2. Register helpers paste `reg` and `field` tokens into names such as `reg##__##field##_MASK` and `reg##__##field##__SHIFT`.
3. Callers use those generated constants to construct values for MMIO reads, writes, read-modify-writes, golden settings, debug setup, RAS tables, performance monitor programming, or clock/power gating configuration.
4. A wrong mask or shift in this chunk can alter which hardware field a later register operation touches, even though this chunk itself never executes.

The direct GC 9.4.2 include sites visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no hardware access.
- Consumers may use these constants to modify RLC SPM state, RLC/RMI/DB performance counter selection state, GPU IOV perf counter addressing/data state, pwrdec clock-gating state, per-CU test/override state, TCC disable state, SQ force-on state, and SQ power throttling state.
- Many fields are reserved masks. Consumers should preserve reserved bits unless hardware documentation or generated golden settings explicitly say otherwise.
- The per-CU `CGTS_CU0` through `CGTS_CU15` definitions encode a regular register shape. Software that loops over CU instances can depend on matching field layout across instances, but must still use the correct per-register offset from the paired offset header.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` split `FORCE_CU_ON` bitmaps into SH0 low 16 bits and SH1 high 16 bits. Treating them as a single unshifted CU mask would write the wrong shader-half field.

## Dependencies

- Paired register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; this chunk only defines field positions and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines generic field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines SOC15 register address and field helper macros such as `SOC15_REG_OFFSET`, `WREG32_FIELD15`, and related forms.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` includes this header for Aldebaran/GC 9.4.2 graphics support and related RAS/golden-setting logic.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` includes this header for KFD/debug-facing Aldebaran support.
- Similar generated GC/GCA shift-mask headers contain related macro families, but this file is the GC 9.4.2 contract and should not be blindly synchronized with another ASIC version.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting helpers require the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Mask/shift pairs must agree. For example, a field shifted by `0x10` should have a mask occupying the corresponding high-half bits; mismatches compile cleanly but corrupt downstream field encoding.
- Some registers in this chunk are intentionally repetitive. A deduplication or generation repair pass must not collapse per-CU or per-clock-control definitions just because the field layouts are similar.
- The chunk has boundary-incomplete registers. `DB_PERFCOUNTER0_SELECT` is missing its shift definitions from the previous chunk, and `CGTT_SX_CLK_CTRL4` is missing most masks from the next chunk.
- Reserved fields are visible and sometimes wide, such as upper bits in sample-delay registers or TCPI control registers. Writing nonzero reserved bits can be a hardware compatibility risk.
- The RMI perf selector masks are 9-bit event fields (`0x000001FFL`/`0x0007FC00L`), while DB selector masks in this chunk are 10-bit event fields (`0x000003FFL`/`0x000FFC00L`). Reusing event packing code across blocks must account for that width difference.
- Clock-gating override registers contain both stall override and soft override fields. Confusing those similarly named fields can force clocks on/off incorrectly or mask busy/stall behavior.
- `CGTT_SX_CLK_CTRL0` has a visible `SOFT_OVERRIDE7` field, while `CGTT_SX_CLK_CTRL1` through the visible part of `CGTT_SX_CLK_CTRL4` expose `SOFT_OVERRIDE6` down to lower indices. Instance-specific gaps must be preserved.

## Unresolved Cross-Chunk References

- Lines before 17363 contain the `DB_PERFCOUNTER0_SELECT` comment and its `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` shift macros.
- Lines after 19708 contain the rest of `CGTT_SX_CLK_CTRL4`, including `SOFT_OVERRIDE4` through `SOFT_OVERRIDE0` shifts and all visible masks for that register, then the next register block beginning with `TD_CGTT_CTRL`.
- The matching `gc_9_4_2_offset.h` register addresses are outside this chunk, so absolute MMIO addresses cannot be derived here.
- Field value meanings, legal enumerations, reset values, and side effects are not encoded in this header and must come from hardware documentation, generated register databases, or consuming driver code.
- Runtime sequencing for safe RLC SPM setup, performance counter programming, GPU IOV perf counter access, CU clock/power override writes, and TCC disable writes lives outside this generated header.


### chunk_82723f9523fa_0009 lines 19709-22073

# Chunk Research: chunk_82723f9523fa_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 19709-22073

## Scope

This chunk is part of a generated AMD GC 9.4.2 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, branches, loops, or runtime side effects are defined in this line range.

The exported API pattern is consistent throughout the chunk:

- `REGISTER__FIELD__SHIFT` gives the field bit offset.
- `REGISTER__FIELD_MASK` gives the field bit mask.

Consumers pair these masks with the matching register address definitions from the GC 9.4.2 offset header and with driver bitfield helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`.

## Register Groups and API Surface

### Clock-Gating and Clock-Control Fields, Lines 19709-20328

The chunk starts mid-register in `CGTT_SX_CLK_CTRL4`; the comment and the first shift definitions are before this line range. The visible fields complete SX clock-control masks and then define a broad set of CGTT/SCLK control registers:

- `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_TCP_TCR_CLK_CTRL`, and `CGTT_TCI_TCR_CLK_CTRL` use the common pattern of `ON_DELAY`, `OFF_HYSTERESIS`, optional `SPARE` or `RESERVED`, `SOFT_STALL_OVERRIDE[7:0]`, and `SOFT_OVERRIDE[7:0]`.
- `TCX_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL2`, `TCC_CGTT_SCLK_CTRL3`, and `TCA_CGTT_SCLK_CTRL` expose smaller SCLK override subsets and hysteresis fields for texture/cache blocks.
- `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, and `GRBM_CGTT_CLK_CNTL` cover depth/color/command/RLC/GRBM clock control.
- `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, and `CGTT_CPC_CLK_CTRL` include `MGLS_OVERRIDE` plus `SOFT_OVERRIDE_PERFMON`, `SOFT_OVERRIDE_DYN`, and `SOFT_OVERRIDE_REG`.
- `RLC_GFX_RM_CNTL` exposes `RLC_GFX_RM_VALID` plus a wide reserved field.
- `SE_CAC_CGTT_CLK_CTRL` and `GC_CAC_CGTT_CLK_CTRL` expose CAC-related dynamic/register override bits.

These definitions are low-level power/clocking contracts. They are not self-describing about required sequencing, so runtime call sites must know whether a bit can be changed live or only during reset, suspend, or bring-up paths.

### Render Backend and Depth/Stencil Registers, Lines 20330-20717

The `gc_rbdec` address block begins at line 20330 and covers depth backend, color/render-backend redundancy, and backend-disable controls.

Depth backend debug and behavior registers include:

- `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, and `DB_DEBUG4`, with fields for disabling or forcing compression, HiZ/HiS, fast Z/stencil, surface sync, viewport behavior, EQAA behavior, forwarding/write-combine paths, process reset, context suspend handling, over-rasterization fixes, tile-cache eviction, and many other debug or workaround bits.
- `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_FREE_CACHELINES`, `DB_FIFO_DEPTH1`, and `DB_FIFO_DEPTH2`, which describe credits, cacheline depths, FIFO depths, flush thresholds, and auto-flush controls.
- `DB_SUBTILE_CONTROL`, which maps MSAA sample-count-specific subtile dimensions for 1x, 2x, 4x, 8x, and 16x modes.
- `DB_EXCEPTION_CONTROL`, `DB_RING_CONTROL`, `DB_MEM_ARB_WATERMARKS`, and `DB_RMI_CACHE_POLICY`, covering panic-disable bits, counter control, memory-arbiter watermark fields, and cache policy bits for Z/S/HTILE/CC/FMASK/CMASK/DCC reads and writes.
- `DB_DFSM_CONFIG`, `DB_DFSM_WATERMARK`, `DB_DFSM_TILES_IN_FLIGHT`, `DB_DFSM_PRIMS_IN_FLIGHT`, `DB_DFSM_WATCHDOG`, `DB_DFSM_FLUSH_ENABLE`, and `DB_DFSM_FLUSH_AUX_EVENT`, which expose the DB DFSM bypass/flush/watermark/watchdog/event controls.

Render-backend topology and enablement fields include:

- `CC_RB_REDUNDANCY` and `GC_USER_RB_REDUNDANCY`, each with failed-RB and redundancy-enable fields for two RB groups.
- `CC_RB_BACKEND_DISABLE` and `GC_USER_RB_BACKEND_DISABLE`, each exposing an 8-bit backend-disable mask.

### Graphics Backend Addressing and Tiling, Lines 20718-21290

This section defines the GPU backend address configuration and tiling layout constants:

- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` expose topology fields such as `NUM_PIPES`, `PIPE_INTERLEAVE_SIZE`, `MAX_COMPRESSED_FRAGS`, `BANK_INTERLEAVE_SIZE`, `NUM_BANKS`, `SHADER_ENGINE_TILE_SIZE`, `NUM_SHADER_ENGINES`, `NUM_GPUS`, `MULTI_GPU_TILE_SIZE`, `NUM_RB_PER_SE`, `ROW_SIZE`, `NUM_LOWER_PIPES`, and `SE_ENABLE`.
- `GB_BACKEND_MAP`, `GB_GPU_ID`, and `CC_RB_DAISY_CHAIN` expose backend routing, GPU ID, and per-RB daisy-chain nibbles.
- `GB_TILE_MODE0` through `GB_TILE_MODE31` repeat the same field layout: `ARRAY_MODE`, `PIPE_CONFIG`, `TILE_SPLIT`, `MICRO_TILE_MODE_NEW`, and `SAMPLE_SPLIT`.
- `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` repeat `BANK_WIDTH`, `BANK_HEIGHT`, `MACRO_TILE_ASPECT`, and `NUM_BANKS`.

These macros form a compact generated table schema. Consumers may calculate register names or offsets by index in nearby offset headers, but this chunk itself exposes each indexed mode as separate preprocessor names.

### Color Backend Control and Arbitration, Lines 21291-21487

The color backend block defines cache, blend, FIFO, memory-arbiter, and DCC controls:

- `CB_HW_CONTROL` contains cache eviction-point fields for CM/FC/CC plus many boolean optimization, blend, resolve, conflict-priority, serializer, and pixel-quad behavior controls.
- `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, and `CB_HW_CONTROL_3` expose cache tag counts, FIFO depths, RMI credits, assumed depths, chicken bits, early write ack/nack controls, prefetch counts, clock-gating disables, bug-workaround disables, and RMI forcing bits.
- `CB_HW_MEM_ARBITER_RD` and `CB_HW_MEM_ARBITER_WR` share a weighted arbiter layout for read/write modes, urgent-age handling, age-breaking, per-client weights, decay, scaling, and grouped-last handling.
- `CB_DCC_CONFIG` covers DCC overwrite combiner depth/disable fields, constant encode disable, read-return skid FIFO depth, DCC cache eviction point, and DCC cache tag count.
- User-visible RB redundancy/backend-disable mirrors appear as `GC_USER_RB_REDUNDANCY` and `GC_USER_RB_BACKEND_DISABLE`.

### RLC Control, Timers, Power, and SERDES, Lines 21490-22073

The `gc_rlcpdec` address block begins at line 21490. It defines RLC control/status, safe-mode handshakes, GPM timers, load-balancing, power-gating, clock counters, and SERDES access fields.

RLC core and safe-mode fields include:

- `RLC_CNTL`, with enable, retry, read-cache-disable, and step bits.
- `RLC_STAT`, with RLC/SRM/GPM/SPM/MC busy bits and thread busy bits.
- `RLC_SAFE_MODE` and `RLC_RLCV_SAFE_MODE`, each exposing `CMD`, `MESSAGE`, `RESPONSE`, and reserved fields.
- `RLC_RLCV_COMMAND`, `RLC_UCODE_CNTL`, `RLC_GPM_THREAD_RESET`, `RLC_GPM_THREAD_PRIORITY`, and `RLC_GPM_THREAD_ENABLE`.

Timer, timestamp, and counter fields include:

- `RLC_REFCLOCK_TIMESTAMP_LSB/MSB`, `RLC_GPM_TIMER_INT_0` through `_3`, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, `RLC_LB_CNTR_MAX`, `RLC_LB_CNTR_INIT`, `RLC_LOAD_BALANCE_CNTR`, `RLC_GPU_CLOCK_COUNT_LSB/MSB`, `RLC_CAPTURE_GPU_CLOCK_COUNT`, `RLC_CLK_COUNT_GFXCLK_LSB/MSB`, `RLC_CLK_COUNT_REFCLK_LSB/MSB`, `RLC_CLK_COUNT_CTRL`, `RLC_CLK_COUNT_STAT`, `RLC_GPU_CLOCK_32_RES_SEL`, and `RLC_GPU_CLOCK_32`.

Power, clock-gating, and load-balance fields include:

- `RLC_MEM_SLP_CNTL`, `RLC_LB_CNTL`, `RLC_MGCG_CTRL`, `RLC_PG_DELAY_2`, `RLC_GPM_STAT`, `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, `RLC_DYN_PG_STATUS`, `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_CU_STATUS`, `RLC_LB_INIT_CU_MASK`, `RLC_LB_ALWAYS_ACTIVE_CU_MASK`, `RLC_LB_PARAMS`, `RLC_THREAD1_DELAY`, `RLC_PG_ALWAYS_ON_CU_MASK`, `RLC_MAX_PG_CU`, and `RLC_AUTO_PG_CTRL`.

SERDES and master-mask fields include:

- `RLC_SERDES_WR_NONCU_MASTER_MASK_1` and `RLC_SERDES_NONCU_MASTER_BUSY_1`, covering second-bank SE/GC/TC/EA/spare master masks and busy bits.
- `RLC_SERDES_RD_PENDING`, `RLC_SERDES_RD_MASTER_INDEX`, `RLC_SERDES_RD_DATA_0/1/2`, `RLC_SERDES_WR_CU_MASTER_MASK`, and `RLC_SERDES_WR_NONCU_MASTER_MASK`.
- `RLC_SERDES_WR_CTRL` starts at line 22063 and is incomplete in this chunk. Visible shift fields cover `BPM_ADDR`, power down/up, P1/P2 selection, write/read command, read-data reset, short format, and `BPM_DATA`; later shift fields and all masks continue after line 22073.

## Control Flow

There is no executable C control flow in this chunk. The practical control flow is external:

1. Driver code includes this generated header.
2. Register-address macros from the matching offset header identify MMIO locations.
3. Runtime paths read, construct, modify, or poll register values using these `SHIFT` and `MASK` constants.

The most visible sequencing dependencies are implied by register families rather than expressed in code here: RLC safe-mode commands require polling response/status bits, clock-gating changes require hardware-safe timing, backend-disable/topology fields must align with discovered hardware configuration, and SERDES command bits require paired control/data/busy handling.

## State

The chunk describes hardware state rather than software-owned memory state.

- Clock/power state: CGTT, SCLK, MGCG, CGCG, CGLS, power-gating, memory sleep, load-balance, and always-active CU masks.
- Debug/workaround state: DB/CB debug bits, chicken bits, bug-workaround toggles, reset/process controls, and optimization disables.
- Topology/configuration state: GB address configuration, backend map, daisy chain, tile modes, macrotile modes, RB redundancy, backend-disable masks, and GPU ID.
- Flow-control state: credits, watermarks, cacheline/FIFO depths, memory arbiter weights, DFSM watermarks, watchdogs, and flush-event selectors.
- Status/observation state: RLC busy/status bits, GPM status, timer status, clock-counter valid bits, SERDES busy/pending bits, power-gating status masks, and work-pending CU masks.
- Command/window state: safe-mode command/response fields, SERDES read/write control/data/index fields, jump-table restore address, and ucode flags.

## Dependencies

- This header depends on the C preprocessor and the outer include guard and generated-file context defined outside this chunk.
- It is paired with GC 9.4.2 register address macros, typically from `gc_9_4_2_offset.h`; this file only supplies shifts and masks.
- Runtime use depends on AMDGPU register helper macros and SOC15 register access wrappers used elsewhere in the driver tree.
- The semantic correctness of many fields depends on hardware documentation or generated ASIC register databases; the macro names alone do not encode access type, reset value, write-one-to-clear behavior, read-only status, or required sequencing.
- Similar RLC safe-mode and tile-mode macro patterns are used by other AMD GPU generations in the repository, but this chunk is the GC 9.4.2-specific bit layout contract.

## Risks

- This is generated hardware contract data. Manual edits can compile cleanly while corrupting register programming, polling, or power sequencing.
- Many masks use the high bit and the `L` suffix, such as `0x80000000L` and `0xFFFFFFFFL`; consumers should preserve unsigned 32-bit register handling to avoid signedness surprises.
- Clock-gating, power-gating, reset, SERDES, backend-disable, and debug/workaround fields can affect GPU liveness. Incorrect writes may hang a block, hide a backend, break tiling, disturb RLC firmware, or make power-management state transitions unreliable.
- Repeated indexed families such as `GB_TILE_MODE0..31` and `GB_MACROTILE_MODE0..15` are easy to treat as interchangeable, but actual mode index usage is controlled by matching register offsets and hardware tables outside this chunk.
- Reserved and spare fields are exposed as masks. Call sites must avoid writing arbitrary values into them unless hardware documentation or generated init tables explicitly require it.
- Chunk boundaries split two register definitions. A parser or reviewer using only this chunk will see an incomplete `CGTT_SX_CLK_CTRL4` at the start and an incomplete `RLC_SERDES_WR_CTRL` at the end.

## Unresolved Cross-Chunk References

- `CGTT_SX_CLK_CTRL4` begins before line 19709; its comment, `ON_DELAY`, `OFF_HYSTERESIS`, `RESERVED`, `SOFT_STALL_OVERRIDE[7:0]`, and `SOFT_OVERRIDE6/5` shift definitions are outside this chunk.
- `RLC_SERDES_WR_CTRL` continues after line 22073 with `SRBM_OVERRIDE`, `RSVD_BPM_ADDR`, `REG_ADDR`, and all mask definitions.
- Later `RLC_SERDES_WR_DATA`, `RLC_SERDES_CU_MASTER_BUSY`, and `RLC_SERDES_NONCU_MASTER_BUSY` definitions follow after this range and are needed to complete the visible SERDES access family.
- The matching register offsets, include guard, file-level generation metadata, and any macro consumers are outside this chunk.
- Correct runtime interpretation of debug, power, clock, tiling, and SERDES fields depends on driver call sites and hardware sequencing documentation not present in this generated mask header.


### chunk_2ffb0d40390c_0010 lines 22074-24633

# Chunk Research: chunk_2ffb0d40390c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 22074-24633

## Scope

This chunk is a data-only slice of the generated AMD GC 9.4.2 register shift/mask header. It defines C preprocessor constants for register bitfield offsets and masks; it contains no functions, structs, enums, branches, loops, or executable statements.

The visible range has 2,127 `#define` lines: 1,059 `__SHIFT` definitions and 1,084 `_MASK` definitions. The count is intentionally uneven because the requested range starts inside `RLC_SERDES_WR_CTRL` and ends inside `SPI_WF_LIFETIME_STATUS_1`.

Visible address-block coverage is:

- Continuation of an RLC register block from the previous chunk through line 22917.
- Complete `gc_rmi_rmidec` block from line 22918 through line 23407.
- Complete `gc_shdec` block from line 23408 through line 24470.
- Start of `gc_shsdec` from line 24471 through the partial `SPI_WF_LIFETIME_STATUS_1` definition at line 24633.

## APIs And Data Defined

The public API surface is the generated macro naming contract used by AMD GPU register access code:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the field mask for the same field.
- Consumers combine these macros with register offsets from `gc_9_4_2_offset.h`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, and field helpers such as `REG_SET_FIELD`/`REG_GET_FIELD`.

Major visible RLC definitions include:

- `RLC_SERDES_WR_CTRL`, `RLC_SERDES_WR_DATA`, `RLC_SERDES_CU_MASTER_BUSY`, and `RLC_SERDES_NONCU_MASTER_BUSY`, covering SERDES write/read command bits, power controls, BPM data/address fields, SRBM override, and CU/non-CU busy masks.
- `RLC_GPM_GENERAL_0` through `RLC_GPM_GENERAL_15`, scratch address/data, log size/continuation, interrupt disable/force/status fields, static power-gating status, and GPR registers.
- `RLC_SPM_MC_CNTL`, `RLC_SPM_INT_CNTL`, and `RLC_SPM_INT_STATUS`, defining VMID, policy, perf counter, FED, memory type override, and SPM interrupt/status bitfields.
- `RLC_SRM_*` controls for SRM enable/autoincrement, ARAM/DRAM address/data windows, GPM/RLCV command descriptors, FIFO status, index-control address/data slots 0-7, SRM status, and abort.
- `RLC_CSIB_*`, `RLC_CP_SCHEDULERS`, `RLC_LB_THR_CONFIG_*`, `RLC_SEMAPHORE_*`, `RLC_CP_EOF_INT`, `RLC_SPARE_INT`, `RLC_RLCV_SPARE_INT`, and GPU clock counter capture registers.
- `RLC_GPM_UTCL1_CNTL_0` through `_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_*`, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, and UTCL1 error-address registers for SPM and GPM threads 0-2.
- RLC EDC/DSM fields: `RLC_EDC_CNT`, `RLC_EDC_CNT2`, `RLC_DSM_CNTL`, `RLC_DSM_CNTLA`, `RLC_DSM_CNTL2`, and `RLC_DSM_CNTL2A`, covering SEC/DED counters and data/select/delay/error-injection controls for RLCG, RLCV, TCTAG, SPM scratch, SRM data/address RAMs, and SE0-SE7 SPM scratch RAMs.

The `gc_rmi_rmidec` block defines RMI configuration/status fields:

- `RMI_GENERAL_CNTL`, `RMI_GENERAL_CNTL1`, and `RMI_GENERAL_STATUS` for burst disable, VMID bypass, xbar muxing, RB harvest enable, loopback, skid FIFO error masking/status, busy bits, XNACK FIFO occupancy, and combined error status.
- `RMI_SUBBLOCK_STATUS0` through `_3` for FIFO occupancy/free-space, PRT FIFO usage, and TCIW inflight counters.
- `RMI_XBAR_CONFIG`, `RMI_XBAR_ARBITER_CONFIG`, and `RMI_XBAR_ARBITER_CONFIG_1` for request/RB muxing, arbiter modes, weighted round-robin settings, stall timers, and xbar input enables.
- `RMI_PROBE_POP_LOGIC_CNTL`, `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, `RMI_UTC_UNIT_CONFIG`, `RMI_TCIW_FORMATTER0_CNTL`, `RMI_TCIW_FORMATTER1_CNTL`, and scoreboard control/status registers for UTC permissions, invalidation, XNACK timing, write combining, fault data, flush progress, timestamp flushes, and VMID invalidation state.
- `RMI_CLOCK_CNTRL`, `RMI_UTCL1_STATUS`, and `RMI_SPARE*` for dynamic clock busy/wakeup masks, UTCL1 fault/retry/PRT detection, and spare bitfields.

The `gc_shdec` block defines shader program state:

- Pixel, vertex, geometry, hull, export/local shader program resource fields: `SPI_SHADER_PGM_RSRC1_*`, `SPI_SHADER_PGM_RSRC2_*`, `SPI_SHADER_PGM_RSRC3_*`, `SPI_SHADER_PGM_RSRC4_*`, `SPI_SHADER_LATE_ALLOC_VS`, and program address low/high registers.
- Per-stage user SGPR data windows: `SPI_SHADER_USER_DATA_PS_0` through `_31`, `VS_0` through `_31`, `ES_0` through `_31`, `LS_0` through `_31`, and `COMMON_0` through `_31`.
- GS/HS user-data address registers, ES/LS program address registers, GS/VS linkage resource fields, wave limits, CU enable masks, SIMD-disable masks, SGPR/VGPR counts, LDS sizes, trap/exception bits, streamout bits, and FP16 overflow bits.
- Compute dispatch registers: `COMPUTE_DISPATCH_INITIATOR`, dimensions, start coordinates, per-axis full/partial thread counts, pipeline/perf enable bits, program and dispatch packet addresses, scratch base, `COMPUTE_PGM_RSRC1`, `COMPUTE_PGM_RSRC2`, `COMPUTE_PGM_RSRC3`, VMID, resource limits, static thread management for SE0-SE7, temp-ring size, restart coordinates, thread trace, misc restore/crawler bits, dispatch/threadgroup IDs, relaunch payload, wave restore address, shader checksum, user data 0-15, dispatch end, and nowhere.

The `gc_shsdec` block starts with debug and lifetime instrumentation:

- `SX_DEBUG_1` for SX/DB quad credit and optimization-disable controls.
- `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, and `SPI_GFX_CNTL`.
- `SPI_DSM_CNTL`, `SPI_DSM_CNTL2`, and `SPI_EDC_CNT` for SPI memory DSM data selection, single-write/error-injection, injection delay selection, and SEC/DED counters.
- `SPI_CONFIG_PS_CU_EN` for pixel-shader CU enable and packer-specific CU masks.
- `SPI_WF_LIFETIME_CNTL`, `SPI_WF_LIFETIME_LIMIT_0` through `_9`, and the beginning of `SPI_WF_LIFETIME_STATUS_0` through `_1`, defining sample period, enable, warning thresholds, maximum count fields, and interrupt-sent state.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior only after other driver code includes this header and uses the constants in register programming paths.

Typical consuming flow:

1. GC 9.4.2 implementation code includes both `gc/gc_9_4_2_offset.h` and this `gc/gc_9_4_2_sh_mask.h`.
2. The code chooses a register offset using generated `reg*` offset macros, often through SOC15 register helpers.
3. Field helpers or hand-written bit operations mask and shift values using the definitions in this file.
4. MMIO paths write configuration fields or read status/count fields from hardware.

The file therefore provides compile-time metadata for RLC, RMI, shader-stage, compute-dispatch, SPI, SX, EDC, and DSM control flows implemented elsewhere. It does not define ordering, polling loops, interrupt handling, synchronization, or legal sequencing for those hardware operations.

## State And Data Effects

This header has no mutable software state. The constants describe hardware state layouts that consumers can read or modify.

Hardware state surfaces visible in this range include:

- RLC SERDES command state, GPM/SPM/SRM scratch/log windows, RLC semaphore and interrupt bits, SRM transfer command FIFOs, UTCL1 controls, prewalker triggers, GPU clock counter capture, EDC counters, and DSM/error injection controls.
- RMI crossbar, arbitration, demux, UTC/UTCL1 translation, XNACK, VMID invalidation, scoreboard flush, FIFO occupancy, dynamic clock, and spare configuration/status state.
- Shader-stage program resource state for PS/VS/GS/HS/ES/LS and common user data registers, including program base addresses, SGPR/VGPR allocations, LDS size, CU/SIMD enablement, trap/exception configuration, streamout controls, and wave limits.
- Compute-dispatch state, including dispatch dimensions, starting coordinates, thread counts, program and scratch addresses, resource limits, static CU masks for shader engines 0-7, restart state, thread tracing, relaunch state, wave restore address, and user data.
- SPI/SX instrumentation state for debug controls, DSM/EDC counters, pixel-shader CU enablement, and wavefront lifetime warning/status registers.

Several visible registers are status or event fields rather than simple configuration fields. Examples include `*_BUSY`, FIFO empty/full/occupancy fields, `*_ERROR`, `*_INT*`, `*_STATUS*`, EDC SEC/DED counts, flush in-progress/done fields, `CRAWLER_DONE_*`, and `SPI_WF_LIFETIME_STATUS_*`. Correct read/write semantics must come from the hardware spec and consuming driver code; this chunk only provides bit positions.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; the shift/mask macros are not sufficient for MMIO access without those offsets.
- Direct GC 9.4.2 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, both of which include the matching offset and shift/mask headers.
- Register access depends on AMDGPU/SOC15 helper conventions such as `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, `WREG32*`, `RREG32*`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- KFD and GFX code outside this chunk uses many of the compute and shader register names, including `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_NUM_THREAD_*`, `COMPUTE_PGM_RSRC*`, `COMPUTE_STATIC_THREAD_MGMT_SE*`, and debug trap registers in adjacent parts of the same generated header.
- Field semantics depend on the AMD GC 9.4.2 hardware register database that generated the header. This chunk does not define reset values, access type, side effects, privilege requirements, legal enum values, or required programming order.
- Neighbor chunks of the same file define boundary-split registers and additional address blocks needed for a complete per-file understanding.

## Risks And Invariants

- Macro names are part of the compile-time API. Renaming a field or changing stage/instance suffixes can break token-pasted register-table code even when the numeric mask is unchanged.
- Shift and mask values must remain synchronized. A correct mask with an incorrect shift can silently program the wrong bits.
- Many fields occupy high bits, including masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFF0000L`; consumers must preserve 32-bit unsigned behavior and avoid signed truncation surprises.
- Several field names themselves end in `MASK`, producing macros such as `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK` and `RMI_CLOCK_CNTRL__DYN_CLK_RB0_BUSY_MASK_MASK`. These are generated names, not duplication errors, and manual cleanup would break the naming contract.
- Repeated register families must keep their indices and stage suffixes aligned: `RLC_GPM_GENERAL_0` through `_15`, `RLC_SRM_INDEX_CNTL_*_0` through `_7`, `SPI_SHADER_USER_DATA_*_0` through `_31`, `COMPUTE_STATIC_THREAD_MGMT_SE0` through `_SE7`, and `SPI_WF_LIFETIME_LIMIT_0` through `_9`.
- Status, interrupt, FIFO, EDC, DSM, invalidation, and error-injection fields can have side effects or hardware-specific clear semantics. Generic read-modify-write code must avoid writing unrelated status bits when updating adjacent configuration fields.
- Reserved fields are explicitly masked in many registers. Consumers should not infer that reserved bits are writable or stable just because masks exist.
- The generated header should be treated as ASIC-spec data. Manual edits are high risk unless regenerated or verified against the authoritative register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 22074 contain the beginning of `RLC_SERDES_WR_CTRL`, including shifts for `BPM_ADDR`, `POWER_DOWN`, `POWER_UP`, `P1_SELECT`, `P2_SELECT`, `WRITE_COMMAND`, `READ_COMMAND`, `RDDATA_RESET`, `SHORT_FORMAT`, and `BPM_DATA`; this chunk starts at `SRBM_OVERRIDE__SHIFT`.
- The address-block marker for the initial RLC section is outside this range, so the exact generated address-block name for lines 22074-22917 must be taken from the previous chunk.
- Lines after 24633 contain the missing `SPI_WF_LIFETIME_STATUS_1__INT_SENT_MASK` and the remaining `SPI_WF_LIFETIME_STATUS_*` definitions, plus later `gc_shsdec` registers.
- The matching offset definitions for all registers in this chunk are outside the range in `gc_9_4_2_offset.h`.
- The driver code that sequences RLC SRM commands, RMI/UTCL1 invalidations, shader program setup, compute dispatch setup, DSM/EDC injection, and wavefront lifetime handling is outside this header chunk.
- Legal values for multi-bit fields such as RLC SRM `OP`, `DEST_MEMORY`, RMI xbar/demux/scoreboard modes, shader resource fields, compute order modes, DSM injection controls, and SPI lifetime sample periods are not defined here.


### chunk_a5fe524cbcce_0011 lines 24634-27053

# Chunk Research: chunk_a5fe524cbcce_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 24634-27053

## Scope

This chunk is a generated AMD GC 9.4.2 graphics-core register field header segment. It exports C preprocessor constants for bit shifts and masks; there are no functions, structs, runtime branches, loops, inline helpers, or direct MMIO accesses in this slice. The functional API is the macro namespace consumed by AMDGPU register-packing code.

The slice starts mid-definition with `SPI_WF_LIFETIME_STATUS_1__INT_SENT_MASK` after the rest of `SPI_WF_LIFETIME_STATUS_1` was defined in the previous chunk. It then completes many SPI register field groups, transitions through `// addressBlock: gc_spipdec`, enters `// addressBlock: gc_sqdec`, and ends inside `SQ_IMG_RSRC_WORD3` after only the `DST_SEL_X` and `DST_SEL_Y` shift definitions.

## API Surface

The exported naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible macro groups include:

- `SPI_WF_LIFETIME_STATUS_1` tail and `SPI_WF_LIFETIME_STATUS_2` through `SPI_WF_LIFETIME_STATUS_20`, exposing `MAX_CNT` and `INT_SENT` wavefront lifetime status fields.
- SPI load-balancer, CU mask, GDS credit, SX export/scoreboard, CSQ wavefront active status/count, per-CU wave accounting, and trap-screen address/minimum-GPR registers.
- `gc_spipdec` arbitration/debug/resource reservation registers, including `SPI_ARB_PRIORITY`, arbitration cycle controls, WCL pipe percentages, graphics-debug trap controls/data, compute queue reset, and `SPI_RESOURCE_RESERVE_CU_*` / `SPI_RESOURCE_RESERVE_EN_CU_*` for CU reservation.
- `gc_sqdec` top-level shader queue/configuration registers such as `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, random wave priority, register credits, FIFO sizing, DSM controls, runtime/debug status, memory base/config, timeout, shader-rate, interrupt, UTCL1, CGTS, and trap base/memory-address registers.
- SQC DSM and EDC/parity/error counter groups, including force-uncorrectable-error controls and counter/status fields.
- SQ indirect/debug/timestamp/command registers plus instruction-format field layouts for DS, EXP, FLAT, GLBL, INST, MIMG, MTBUF, MUBUF, SCRATCH, SMEM, SOP, VINTRP, VOP, VOP3P, MFMA, DPP, and SDWA encodings.
- SQ load-balancer counters and per-CU counter selectors.
- SQ thread-trace token word layouts for common, event, instruction, PC, userdata, issue, misc, perf, register, compute-register, timestamp, wave, and wave-start records.
- `SQ_WREXEC_EXEC_HI/LO` and the beginning of buffer/image resource descriptor word layouts: `SQ_BUF_RSRC_WORD0` through `SQ_BUF_RSRC_WORD3`, `SQ_IMG_RSRC_WORD0` through `SQ_IMG_RSRC_WORD2`, and the first two shift fields of `SQ_IMG_RSRC_WORD3`.

These field macros pair with register address/base-index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; for example, this chunk's `SPI_WF_LIFETIME_STATUS_2`, `SQ_CONFIG`, and `SQ_IMG_RSRC_WORD3` field macros correspond to `regSPI_WF_LIFETIME_STATUS_2`, `regSQ_CONFIG`, and `regSQ_IMG_RSRC_WORD3` in that offset header.

## Control Flow

There is no software control flow. The implied hardware programming/readback flow is driven by external AMDGPU code that combines these constants with register offsets:

1. Read SPI wavefront lifetime/status and CSQ active counters by masking status and count fields.
2. Configure SPI arbitration, WCL pipe distribution, graphics-debug trap behavior, compute queue reset, and CU reservation masks/enables.
3. Program SQ/SQC/LDS configuration, memory base/configuration, timeout, interrupt, cache/TLB, debug, and command registers.
4. Use DSM/EDC/parity counter masks to inspect or inject shader/SQC error state.
5. Decode SQ instruction and thread-trace records by applying the instruction/token word field masks to packed 16-bit or 32-bit words.
6. Pack SQ buffer and image resource descriptors from base address, stride, format, selector, VM, swizzle, size, and type fields.

Callers are expected to shift source values by `__SHIFT`, constrain them with the matching `_MASK`, and then write or compare the packed value through AMDGPU register helpers.

## State Represented

The SPI state represented here includes wavefront lifetime counters and interrupt-sent bits, load-balancer controls and counter data, CU selection masks, GDS data/command credits, export and scoreboard buffer sizes, CSQ active wave counts/events, trap-screen memory windows for pipes 0 and 1, arbitration priorities/cycles, workload pipe percentages, graphics-debug wave/trap controls, compute queue reset, and per-CU resource reservation state.

The SQ/SQC state includes shader core configuration, SQC cache and DSM controls, LDS limits, wave priority and register credits, FIFO sizes, runtime and global debug status, shared memory base/configuration, timeout configuration/status, shader-rate configuration, interrupt auto-mask/message/trap controls, UTCL1 controls/status, shader trap base/memory addresses, indirect register addressing, timestamps, host trap status, and command controls.

The error/debug state includes SQC and SQ EDC counters, SEC/DED counts, parity counter fields, force-uncorrectable-error bits, EDC info, and thread-trace token layouts. Several fields are status or counter fields and likely have read-only, clear-on-read, write-one-to-clear, or hardware-latched semantics that are not described by this generated header.

The instruction/resource descriptor state includes packed field definitions for shader instruction encodings, thread trace records, WREXEC execution addresses and memory attributes, buffer resource words, and image resource words. These fields describe binary layouts rather than driver-owned state objects.

## Dependencies

This header depends on surrounding generated GC 9.4.2 register headers for complete use:

- `gc_9_4_2_offset.h` supplies register addresses and base indices for the field macros in this chunk.
- Adjacent chunks in this same `gc_9_4_2_sh_mask.h` supply complete definitions for registers split by the requested line range.
- Driver code outside this file supplies helper macros/functions for read-modify-write, field packing, register access, and interpretation of enum values.

There are no C include dependencies visible inside the chunk itself. The file-level include guard and license are outside this line range.

## Risks

- Hardware ABI sensitivity: any incorrect shift or mask silently targets the wrong hardware bitfield and may corrupt scheduling, trap/debug behavior, CU reservation, cache/TLB configuration, shader execution, trace decoding, or resource descriptor packing.
- Boundary incompleteness: this chunk begins and ends inside register definitions, so a consumer reading only this slice would see incomplete `SPI_WF_LIFETIME_STATUS_1` and `SQ_IMG_RSRC_WORD3` definitions.
- Repetition risk: repeated families such as lifetime counters, CSQ active counters, CU reservation registers, SQC DSM variants, instruction encodings, and thread-trace token words are easy to damage with prefix/index copy mistakes.
- Packed-field width risk: many fields are narrow bit ranges, including 1-bit status/control flags, 4-bit selectors, 8-bit credits, 9-bit counts/events, 10/16/24/31/32-bit address or counter fields, and descriptor format/type fields. Callers must validate or mask values before packing.
- Access-semantics ambiguity: names such as `STATUS`, `COUNT`, `EVENTS`, `INT_SENT`, `RESET`, `CLEAR`, `ERROR`, `ACK`, `FORCE`, and EDC/FUE fields suggest special hardware read/write behavior that is not encoded in the macros.
- Descriptor/trace decoding risk: SQ instruction, resource, and thread-trace layouts must match firmware/hardware expectations exactly; changing them can break profiling, debugging, or shader resource interpretation without compile-time errors.

## Unresolved Cross-Chunk References

- Lines before 24634 contain the comment and remaining shift/mask macros for `SPI_WF_LIFETIME_STATUS_1`.
- Lines after 27053 complete `SQ_IMG_RSRC_WORD3`, including `DST_SEL_Z`, `DST_SEL_W`, `BASE_LEVEL`, `LAST_LEVEL`, `SW_MODE`, `TYPE`, and all matching masks.
- The complete image resource descriptor sequence continues after this chunk with later `SQ_IMG_RSRC_WORD*` registers.
- Register reset values, legal enum meanings, access permissions, write ordering, latch timing, and clear semantics are not visible in this chunk and require default headers, AMDGPU call sites, or hardware documentation.


### chunk_db205cf272b6_0012 lines 27054-29435

# Chunk Research: chunk_db205cf272b6_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`  
Line range: 27054-29435

## Scope

This chunk is a generated AMD GPU GC 9.4.2 register field-mask header segment. It exports preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` bit masks for fields in shader queue descriptors, texture/cache blocks, UTCL1/UTCL2 translation controls, performance counters, and VM L2 fault/status registers. There are no functions, structs, inline helpers, side effects, or executable statements in this chunk.

The chunk begins in the middle of `SQ_IMG_RSRC_WORD3` and ends in the middle of `VM_L2_MM_GROUP_RT_CLASSES`, so both boundary registers depend on adjacent chunks for complete field coverage.

## APIs And Exports

The public API is the macro namespace consumed by AMDGPU driver code that programs or decodes hardware registers. Each register block follows a regular pattern:

- `REGISTER__FIELD__SHIFT`: zero-based bit offset used when packing or extracting a field.
- `REGISTER__FIELD_MASK`: field mask in the register word, generally suffixed with `L` and sized for 32-bit register values.
- Comment-only register labels such as `//TCC_CTRL` and address-block markers such as `// addressBlock: gc_tcdec` group related macros but do not define C symbols.

Major exported groups visible in this chunk:

- SQ descriptor fields: partial `SQ_IMG_RSRC_WORD3`, `SQ_IMG_RSRC_WORD4` through `SQ_IMG_RSRC_WORD7`, `SQ_IMG_SAMP_WORD0` through `SQ_IMG_SAMP_WORD3`, scratch words, and `SQ_M0_GPR_IDX_WORD`.
- SQC UTCL1 controls/status: instruction and data cache UTCL1 control words and status bits for VM response behavior, invalidation, force-miss behavior, FIFO/cache size reduction, and detected fault/retry/PRT conditions.
- `gc_tcdec`: TCP invalidation/status/channel steering/address config, TCP EDC counters, TC L1/L2 load/store/atomic policy tables, volatile policy flags, TCI/TCC/TCA/TCX control, DSM/error-injection, EDC counters, soft reset, writeback/invalidate, and burst controls.
- `gc_tcpdec`: TCP watchpoint address/control registers, GATCL1 controls and EDC/DSM fields, UTCL1 controls/status, TCP DSM controls, and TCP performance counter filters.
- `gc_tpdec`: TD and TA status, EDC, DSM, scratch, feature, and control fields for texture data/address paths.
- `gc_utcl2_atcl2dec`: ATC L2 control, cache data, status, clock-gating, memory light-sleep, DSM index/control, active transaction limits, and real-time class grouping.
- `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_atcl2pfcntrdec`: ATC L2 performance counter config/result-control and low/high counter result fields.
- `gc_utcl2_l2tlbdec`, `gc_utcl2_l2tlbpldec`, and `gc_utcl2_l2tlbprdec`: L2 TLB status, translation-assist request/response fields, performance counter config/result-control, and counter result fields.
- `gc_utcl2_vml2pfdec`: VM L2 controls, status, dummy-page fault controls, protection fault controls/status/address/default-address fields, context identity apertures, identity physical offsets, L2 transaction limits, and partial MM group RT class fields.

## Control Flow

There is no runtime control flow. Inclusion flow is controlled by the C preprocessor: any C translation unit including this header receives these macro definitions. Downstream code controls behavior by combining these constants with register read/modify/write operations, register initialization tables, debugging decoders, or fault reporting paths.

The only structural flow is textual:

1. Register comments introduce a logical register.
2. One or more `*_SHIFT` macros list field offsets.
3. Matching `*_MASK` macros list the corresponding bit masks.
4. Address-block comments split the chunk into hardware decode blocks.

## State Represented

The macros describe hardware state layout, not software-owned state. The represented state includes:

- Image resource and sampler descriptor packing for shader-visible resources: destination component selection, base/last mip levels, swizzle mode, resource type, depth, pitch, metadata address bits, compression, lost color/alpha bits, clamp modes, filters, LOD ranges/biases, border color selection, and scratch offsets.
- UTCL1 and UTCL2 translation/cache behavior: GPUVM defaults, permission mode, response mode, invalidation controls, snoop/force-ack behavior, line-valid/status bits, fragment sizing, cache update policy, VMID mode, LRU update, clock gating, light-sleep timing, and cache DSM controls.
- TCP/TCC/TCA/TCX cache and fabric state: invalidation, busy flags, channel steering, cache address layout, policy tables, volatile policy flags, FIFO depths, clock modes, writeback/invalidation, soft reset, EDC counters, redundancy, and DSM/error-injection controls.
- Texture pipe state: TD/TA busy and FIFO-empty status, control toggles, feature enables, scratch registers, DSM/error-injection fields, and EDC counters.
- Performance counter state for ATC L2 and L2 TLB blocks: event selection, event ranges, modes, enable/clear bits, result select/start/stop triggers, saturation behavior, and low/high counter values.
- VM L2 fault and address-translation state: L2 busy/domain busy flags, parity flags, dummy-page fault controls, protection fault defaults, no-retry/PRT interrupt client masks, retry interrupt enable, fault status fields, fault/default addresses, identity aperture bounds, identity physical offset, transaction limits, clock-gating override, and real-time class bit assignments.

## Dependencies

This header depends on exact agreement with the GPU register specification for GC 9.4.2. The masks are meaningful only when paired with matching register address definitions, typically from sibling generated headers in the same ASIC register tree, and with AMDGPU helper code that applies `SHIFT` and `MASK` values to 32-bit MMIO register values.

The chunk has no C include dependencies of its own, but users usually depend on common bitfield idioms such as masking, shifting, and read/modify/write register helpers. Because the symbols are global preprocessor macros, name uniqueness across included ASIC headers is required.

## Risks

- Any incorrect shift or mask silently programs the wrong hardware bits or decodes status/fault data incorrectly. Risk is highest for fault controls, interrupt masks, cache invalidation, clock-gating, and error-injection fields.
- Several registers use dense repeated fields, such as policy tables, EDC counters, and MM group RT classes. These are easy to corrupt with off-by-one generation errors.
- Some fields occupy the top bit (`0x80000000L`) or full 32-bit masks (`0xFFFFFFFFL`). Consumers must use unsigned-width-safe arithmetic and avoid sign-extension surprises on platforms where plain `long` size or signedness assumptions leak into expressions.
- The header exposes hardware diagnostic and injection controls (`DSM`, `ENABLE_ERROR_INJECT`, `SELECT_INJECT_DELAY`, `TEST_FUE`). Incorrect use outside guarded debug/RAS paths could perturb hardware behavior.
- The chunk includes many similarly named TCP/TCC/TCI/TCA/TCX and ATC/VM fields. Misusing a mask from a neighboring block can compile successfully while targeting an incompatible register layout.
- Because this is a partial chunk of a very large generated file, local review alone cannot prove duplicate macro consistency or full register coverage.

## Unresolved Cross-Chunk References

- `SQ_IMG_RSRC_WORD3` starts before line 27054. This chunk contains `DST_SEL_Z`, `DST_SEL_W`, `BASE_LEVEL`, `LAST_LEVEL`, `SW_MODE`, `TYPE`, and the full visible mask set, but earlier `DST_SEL_X/Y` shift definitions and the register heading are in the prior chunk.
- `SQ_IMG_RSRC_WORD0` through `SQ_IMG_RSRC_WORD2` are outside this chunk but are part of the same image resource descriptor family and should be merged with this chunk for a complete descriptor summary.
- The `gc_tcdec`, `gc_tcpdec`, `gc_tpdec`, `gc_utcl2_*`, and `gc_utcl2_vml2pfdec` address-block markers indicate this chunk is one slice of a larger generated register namespace; related register address definitions and enum values are expected in sibling headers or earlier/later chunks.
- `VM_L2_MM_GROUP_RT_CLASSES` continues after line 29435. This chunk includes shifts through `GROUP_30_RT_CLASS`; `GROUP_31_RT_CLASS` and the corresponding masks continue in the next chunk.
- Any downstream semantic interpretation of field values, such as legal `PERF_MODE`, `CACHE_INVALIDATE_MODE`, clamp/filter encodings, fault reason encodings, or GPUVM response modes, is not present in this mask header and must be resolved from generated enum headers, hardware documentation, or call sites.


### chunk_82c1d94f1b1b_0013 lines 29436-31960

# Chunk Research: chunk_82c1d94f1b1b_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 29436-31960

## Scope

This chunk is part of a generated-style AMD GC 9.4.2 register mask header. It contains preprocessor constants only: register-name comments followed by `#define` pairs for bitfield `__SHIFT` offsets and `_MASK` values. There are no C functions, structs, typedefs, executable statements, or local control-flow constructs in this range.

The slice starts in the middle of `VM_L2_MM_GROUP_RT_CLASSES`, carrying only the final shift and all masks for group RT class bits, and ends on the `//GC_CAC_ACC_SPI1` register comment before that register's bitfield definitions appear in the next chunk.

## APIs and Definitions

The public surface is the macro API consumed by AMDGPU register programming code. Macros are named as:

- `<REGISTER>__<FIELD>__SHIFT` for the field's least-significant bit.
- `<REGISTER>__<FIELD>_MASK` for the field mask within a 32-bit register value.

Major definition groups in this chunk:

- VM L2 and ECC controls: `VM_L2_BANK_SELECT_RESERVED_CID`, `VM_L2_BANK_SELECT_RESERVED_CID2`, `VM_L2_CACHE_PARITY_CNTL`, `VM_L2_CGTT_CLK_CTRL`, `VM_L2_CGTT_BUSY_CTRL`, `VML2_MEM_ECC_*`, `VML2_WALKER_MEM_ECC_*`, `UTCL2_MEM_ECC_*`, `UTCL2_EDC_MODE`, and `UTCL2_EDC_CONFIG`.
- `gc_utcl2_vml2pldec`: `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, plus `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.
- `gc_utcl2_vml2prdec`: `MC_VM_L2_PERFCOUNTER_LO` and `MC_VM_L2_PERFCOUNTER_HI`.
- `gc_utcl2_vml2vcdec`: `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_CONTEXTS_DISABLE`, invalidate engine semaphore/request/ack registers for engines 0-17, invalidate address-range registers for engines 0-17, and VM context page-table base/start/end address registers for contexts 0-15.
- `gc_utcl2_vmsharedhvdec`: per-VF frame-buffer size/offset registers for VF0-VF15, four MARC base/reloc/length register sets, PCIe ATS enable controls for PF and VF0-VF15, active function ID, and XGMI GPU IOV enable bits.
- `gc_utcl2_vmsharedpfdec`: PF/shared aperture and memory mapping controls such as `MC_VM_FB_OFFSET`, system aperture default address, steering, virtual reset request, memory light-sleep timing, cacheable DRAM aperture, local HBM aperture/lock, `UTCL2_CGTT_CLK_CTRL`, XGMI LFB controls, and host mapping mode.
- `gc_utcl2_vmsharedvcdec`: FB/AGP/system aperture bounds and `MC_VM_MX_L1_TLB_CNTL`.
- `gccacind`: GC CAC control, override select/value, per-block CAC weight registers, and accumulator registers through `GC_CAC_ACC_SPI0`; the `GC_CAC_ACC_SPI1` header comment is present but its macros are outside this chunk.

## Control Flow

There is no runtime control flow. The only ordering is declaration order in the header:

1. Continuation of VM L2 masks from the previous chunk.
2. VM L2 reservation, parity, clock-gating, ECC, and EDC bitfields.
3. UTCL2 VM performance counter configuration and result bitfields.
4. VM context, invalidation, and page-table address families repeated by context or engine index.
5. Shared HV/PF/VC VM aperture and virtualization families.
6. Beginning of the GC CAC indirect block.

Any apparent flow, such as invalidate `SEM` -> `REQ` -> `ACK` or low/high address pairs, is hardware protocol implied by register naming, not code implemented in this header.

## State and Data Model

The macros describe 32-bit register layouts and bit ranges. Important state families visible here include:

- VM L2 reserved client state: two reserved CID registers encode read/write client IDs, enable state, and cache invalidation/private invalidation controls.
- Error injection and reporting state: VML2, VML2 walker, and UTCL2 ECC index/control/status registers share the same delay, injection, SEC/DED counter, write-counter, test FUE, UCE, and FED fields.
- VM context state: contexts 0-15 share identical `CNTL` fields for context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- Invalidation state: engines 0-17 expose semaphore bits, per-VMID invalidate request bits, flush type, L2/L1 invalidate selectors, protection-fault status clearing, logging, per-VMID acknowledgements, and logical page address range low/high fields.
- Address aperture state: page-table base/start/end registers split logical page numbers across LO32 and HI32 words; frame-buffer, AGP, system aperture, cacheable DRAM, local HBM, MARC, and XGMI/LFB fields define address windows and relocation ranges.
- Virtualization state: VF0-VF15 fields appear in per-VF FB size/offset, PCIe ATS control, XGMI GPU IOV enable, active function ID, and virtual reset request fields.
- GC CAC state: `GC_CAC_CNTL` controls force-disable, threshold, block ID, and signal ID; `GC_CAC_OVR_SEL`/`GC_CAC_OVR_VAL` expose full 32-bit override values; `GC_CAC_WEIGHT_*` registers pack one or two 16-bit signal weights; `GC_CAC_ACC_*` registers expose full 32-bit accumulator fields.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It must be included together with the matching address-offset header, likely the companion `gc_9_4_2_offset.h`, because this file provides field masks/shifts but not register addresses.
- Callers are expected to combine these macros with AMDGPU register access helpers or generic bitfield utilities. This chunk itself defines no helper functions.
- Macro naming must remain synchronized with hardware register names and with any code that token-pastes register and field names.
- The chunk is internally repetitive by hardware instance index. Consumers may rely on the existence of contiguous suffix families such as `VM_CONTEXT0`-`VM_CONTEXT15`, `VM_INVALIDATE_ENG0`-`VM_INVALIDATE_ENG17`, `MC_VM_FB_SIZE_OFFSET_VF0`-`VF15`, and `VM_PCIE_ATS_CNTL_VF_0`-`VF_15`.

## Risks and Edge Cases

- Boundary risk: line 29436 begins inside `VM_L2_MM_GROUP_RT_CLASSES`; the earlier group shift definitions and register comment are in the previous chunk. A per-file report must merge this with chunk 0012 to avoid treating these masks as orphaned.
- Boundary risk: line 31960 contains only `//GC_CAC_ACC_SPI1`; the corresponding shift/mask macros start in chunk 0014. A merger should attach this comment to the following chunk's definitions.
- Generated-header fragility: changing names, numeric values, or suffix spelling can silently break register programming code at compile time or, worse, write wrong hardware bits if masks remain syntactically valid.
- Repetition risk: many families are copied across indices with identical layouts. Manual edits can introduce one-off inconsistencies across contexts, engines, VFs, or CAC blocks.
- Width/sign risk: constants use `L` suffixes and include high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`; users should treat register values as unsigned 32-bit quantities to avoid signed-long surprises on platforms where `long` width/sign affects expressions.
- Protocol risk: invalidate request, acknowledgement, and range registers are just bit definitions. Correct sequencing, polling, and synchronization must be implemented by users elsewhere.
- Hardware-configuration risk: fields that enable ATS, XGMI GPU IOV, VM contexts, PF/VF resets, ECC injection, cache invalidation, and CAC overrides can affect memory translation, virtualization isolation, diagnostics, and power/performance behavior if used with incorrect values.

## Unresolved Cross-Chunk References

- Previous chunk 0012 contains the start of `VM_L2_MM_GROUP_RT_CLASSES`, including its comment and most/all `__SHIFT` definitions before the final group-31 shift line captured here.
- Next chunk 0014 contains the bitfield definitions for `GC_CAC_ACC_SPI1` and likely the remainder of the `gccacind` accumulator family.
- Register addresses, enum meanings for fields such as performance selectors, flush type, steering mode, memory type, and hardware sequencing semantics are not defined in this mask header slice and must be resolved from companion offset headers, AMDGPU users, or hardware documentation.


### chunk_cc11acbb1f71_0014 lines 31961-33003

# Chunk Research: chunk_cc11acbb1f71_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 31961-33003

## Scope

This chunk is the closing slice of a generated AMD GC 9.4.2 register shift/mask header. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, register comments, two visible address-block comments, and the file-closing `#endif`. There are no C functions, structs, storage objects, runtime branches, loops, or direct MMIO operations in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU GC 9.4.2 code through `REG_GET_FIELD`, `REG_SET_FIELD`, and related register helper conventions. In this tree, `gc_9_4_2_sh_mask.h` is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, alongside the matching `gc_9_4_2_offset.h`.

This range contains 818 `#define` lines, 216 comment lines, and 8 blank lines. It starts inside the `GC_CAC_ACC_SPI1` register definition because the register comment is immediately before the requested range, and it ends at the header guard terminator.

## APIs And Register Blocks

### GC CAC Accumulators, Weights, And Overrides

Lines 31961-32458 finish a large `GC_CAC_*` macro area for graphics core CAC accounting and override registers.

The accumulator registers expose full-width or split-width count/value fields:

- `GC_CAC_ACC_SPI1` through `GC_CAC_ACC_SPI5`: full 32-bit `ACCUMULATOR_31_0` fields for SPI accumulators.
- `GC_CAC_ACC_EA0` through `EA5`, `GC_CAC_ACC_RMI0`, `GC_CAC_ACC_UTCL2_ATCL20` through `ATCL24`: full 32-bit accumulator fields.
- `GC_CAC_ACC_SQ0_LOWER` through `SQ8_LOWER` and `GC_CAC_ACC_SQ0_UPPER` through `SQ8_UPPER`: lower registers expose `ACCUMULATOR_31_0`; upper registers expose `ACCUMULATOR_39_32`, so consumers must combine two registers for 40-bit SQ accumulator values.
- `GC_CAC_ACC_SX0`, `SXRB0`, `SXRB1`, `TA0`, `TCC0` through `TCC4`, `TCP0` through `TCP4`, `TD0` through `TD5`, `VGT0` through `VGT2`, `WD0`, `CU0` through `CU13`, `BCI1`, `UTCL2_ROUTER0` through `ROUTER9`, `UTCL2_VML20` through `VML24`, and `UTCL2_WALKER0` through `WALKER4`: full 32-bit accumulator fields.

The weight registers expose packed 16-bit signal weights:

- `GC_CAC_WEIGHT_UTCL2_ATCL2_0` and `_1` each hold two 16-bit signal weights, and `_2` holds one visible 16-bit signal weight.
- `GC_CAC_WEIGHT_EA_0` through `_2` hold EA signal weights in low/high 16-bit halves.
- `GC_CAC_WEIGHT_RMI_0` holds one 16-bit RMI signal weight.
- `GC_CAC_WEIGHT_UTCL2_ROUTER_0` through `_4` hold router signal weights `SIG0` through `SIG9` in low/high 16-bit halves.
- `GC_CAC_WEIGHT_UTCL2_VML2_0` through `_2` hold VML2 signal weights `SIG0` through `SIG4`.
- `GC_CAC_WEIGHT_UTCL2_WALKER_0` through `_2` hold walker signal weights `SIG0` through `SIG4`.

The override registers follow a repeated `OVRRD_SELECT` plus `OVRRD_VALUE` layout, with field widths varying by block size:

- Narrow one-bit selectors: `RMI`, `IA`, `PC`, `SC`, `CU`, `SX`, `SXRB`, `TA`, and `WD`.
- Two-to-six-bit selector groups: `BCI`, `CB`, `CP`, `DB`, `GDS`, `LDS`, `PA`, `SPI`, `TCC`, `TCP`, `TD`, `VGT`, `EA`, `UTCL2_ATCL2`, `UTCL2_VML2`, and `UTCL2_WALKER`.
- Wide selector groups: `GC_CAC_OVRD_SQ` uses a 9-bit select/value pair, and `GC_CAC_OVRD_UTCL2_ROUTER` uses a 10-bit select/value pair.

### Stall, Throttle, Power-Break, And Fixed-Pattern Counters

Lines 32459-32618 define masks for stall/throttle pattern registers and fixed-pattern performance counters:

- `EDC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: 15-bit EDC stall pattern fields packed two per register except the final single-pattern register.
- `PCC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: same 15-bit packed pattern structure for PCC stall patterns.
- `PCC_THROT_REINCR_FIRST_PATN_1_8`, `_9_16`, and `_17_20`: 3-bit reincrement first-pattern selectors packed at four-bit spacing, covering patterns 1-20.
- `PCC_THROT_DECR_FIRST_PATN_1_4` and `_5_7`: 5-bit decrement first-pattern selectors packed at byte spacing, covering patterns 1-7.
- `PWRBRK_STALL_PATTERN_CTRL`: power-break step interval, begin step, end step, and throttle-pattern bit-count fields.
- `PWRBRK_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: 15-bit power-break stall pattern fields.
- `PCC_PWRBRK_HYSTERESIS_CTRL`: 8-bit maximum hysteresis.
- `FIXED_PATTERN_PERF_COUNTER_CTRL`: fixed-pattern perf counter enable and log index fields.
- `FIXED_PATTERN_PERF_COUNTER_1` through `_10`: 17-bit counter value fields.

These are compile-time field descriptions for power/throttle/stall monitoring and do not encode the policy that selects pattern values.

### `secacind` Address Block

Lines 32623-32638 introduce `addressBlock: secacind` and define three SE CAC indirect registers:

- `SE_CAC_CNTL`: `CAC_FORCE_DISABLE`, `CAC_THRESHOLD`, `CAC_BLOCK_ID`, and `CAC_SIGNAL_ID`.
- `SE_CAC_OVR_SEL`: full-width override select value.
- `SE_CAC_OVR_VAL`: full-width override value.

This block is a compact control surface for selecting a CAC block/signal, configuring a threshold, forcing CAC disable, and applying full-width override select/value data.

### `sqind` Address Block And Wave Debug Registers

Lines 32641-32906 introduce `addressBlock: sqind` and define SQ indirect wave/debug register fields:

- `SQ_DEBUG_STS_LOCAL`: local busy bit and wave-level field.
- `SQ_DEBUG_CTRL_LOCAL`: low unused byte plus two performance-selection bits for non-wave VALU MFMA and VALU MFMA MOPS instruction counting.
- `SQ_WAVE_VALID_AND_IDLE`: full-width wave-slot bitmap.
- `SQ_WAVE_MODE`: floating-point round/denorm mode fields, clamp/IEEE/LOD flags, exception-enable field, FP16 overflow flag, POPS packer bits, performance disable, GPR index enable, vector skip, and CSP field.
- `SQ_WAVE_STATUS`: SCC, SPI/user priority, privilege/trap/thread-trace/export readiness, EXEC/VCC zero flags, threadgroup/barrier/halt/trap state, valid/ECC/perf/replay/fatal halt, and must-export bits.
- `SQ_WAVE_TRAPSTS`: exception, save-context, illegal-instruction, high exception bits, exception cycle, XNACK error, and DP rate fields.
- `SQ_WAVE_HW_ID`: wave, SIMD, pipe, CU, shader-array/shader-engine, threadgroup, VM, queue, state, and ME identifiers.
- `SQ_WAVE_GPR_ALLOC`: VGPR base/size, accumulator-vector offset, SGPR base, and SGPR size fields.
- `SQ_WAVE_LDS_ALLOC`: LDS base and size fields.
- `SQ_WAVE_IB_STS`: VM/export/LGKM/VALU counters, first replay, replay count, and high VM count bits.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI`: low 32 bits and high 16 bits of the wave PC.
- `SQ_WAVE_INST_DW0` and `SQ_WAVE_INST_DW1`: full-width instruction dwords.
- `SQ_WAVE_IB_DBG0` and `SQ_WAVE_IB_DBG1`: instruction-buffer state, PC validity, prefetch counters, buffer pointers, instruction-stream/ECC/hybrid/kill state, XNACK flags, TA reset need, and queue/replay/misc counters.
- `SQ_WAVE_FLUSH_IB`: full-width unused field, likely used as a write target for an instruction-buffer flush side effect.
- `SQ_WAVE_TTMP0`, `TTMP1`, `TTMP3` through `TTMP15`: full-width trap temporary data registers. `TTMP2` is not visible in this chunk.
- `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI`: full-width M0 and EXEC mask halves.

These names expose the bit layout for wave inspection, debug state, trap status, register allocation, program counter capture, and active-lane state.

### SQ Interrupt Word Layouts

Lines 32907-33000 define packed SQ interrupt word formats:

- `SQ_INTERRUPT_WORD_AUTO_CTXID`, `_AUTO_HI`, and `_AUTO_LO`: thread-trace, WLT, buffer-full, timestamp, host overflow, immediate overflow, UTC error, SE ID, and encoding fields split between combined context-ID and hi/lo layouts.
- `SQ_INTERRUPT_WORD_CMN_CTXID` and `_CMN_HI`: common SE ID and encoding fields.
- `SQ_INTERRUPT_WORD_WAVE_CTXID`, `_WAVE_HI`, and `_WAVE_LO`: interrupt data payload, shader hardware identity, privilege bit, wave/SIMD/CU/VM/SE IDs, and encoding fields.

These layouts match the general KFD interrupt parsing model for GFX9-era SQ interrupt context words, although `amdkfd/kfd_int_process_v9.c` carries local copies of several of these definitions rather than including this generated header directly.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, combines these field constants with matching register offsets, and invokes AMDGPU register helper macros for reads, writes, updates, and field extraction.

The implicit hardware flows represented by field names include:

- CAC monitoring flow: select CAC block/signals, program weights and overrides, read accumulator values, and combine split lower/upper SQ accumulator fields where needed.
- Throttle and power-break flow: program stall patterns, first-pattern selectors, step intervals, hysteresis, and fixed-pattern perf counter logging.
- SE CAC indirect flow: select an SE CAC target block/signal, apply threshold/disable controls, and program override select/value registers.
- SQ wave debug flow: inspect wave occupancy, mode/status/trap state, hardware identity, register allocation, LDS allocation, outstanding counters, PC, current instruction dwords, instruction-buffer debug state, trap temporaries, M0, and EXEC state.
- SQ interrupt decode flow: classify interrupt encoding and extract data, privilege, wave/SIMD/CU/SE, VM, and timestamp/overflow/thread-trace status from packed context words.

Ordering requirements, polling loops, read side effects, write-one-to-clear behavior, indirect-register index setup, and hardware sequencing are not encoded here.

## State

All symbols in this chunk are immutable compile-time constants. The runtime state represented by those constants includes:

- Counter state: CAC accumulators, fixed-pattern perf counters, SQ outstanding wait counters, replay counters, and instruction-buffer debug counters.
- Configuration state: CAC weights, CAC override selectors/values, stall/throttle/power-break patterns, hysteresis, SE CAC threshold/target selection, SQ wave mode fields, and debug-control selection bits.
- Live status state: local SQ busy/wave level, wave valid/idle slots, wave status/trap status, hardware IDs, instruction-buffer state, ECC state, XNACK state, PC validity, interrupt send context, and overflow/error flags.
- Data windows: 40-bit SQ accumulator halves, wave PC, instruction dwords, TTMP registers, M0, EXEC halves, full-width override values, and interrupt data payload fields.

The macros are untyped preprocessor constants with `L`-suffixed masks. Consumers must pair each `*_SHIFT` and `*_MASK` with the correct register name, address block, and ASIC generation.

## Dependencies

- Depends on matching GC 9.4.2 offset definitions in `gc/gc_9_4_2_offset.h` for register addresses and indirect-register indexes.
- Depends on AMDGPU register helper conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on `gfx_v9_4_2.c` and `amdgpu_amdkfd_aldebaran.c` for actual GC 9.4.2 programming, queue/debug behavior, and interrupt integration.
- Depends on lower-level MMIO/indirect access helpers to select the correct address block, especially for the visible `secacind` and `sqind` regions.
- Depends on generated AMD ASIC register specifications. The repeated accumulator, weight, override, and pattern families should be regenerated from source data rather than manually edited.

## Risks

- The chunk starts mid-register: the `//GC_CAC_ACC_SPI1` comment is outside the requested range, so a per-file merge must reconnect the boundary before treating `GC_CAC_ACC_SPI1` as incomplete or orphaned.
- Split values require careful handling. SQ CAC accumulator registers expose lower 32 bits and upper 8 bits separately; consumers that read only one half or combine without a stable read protocol can report incorrect 40-bit values.
- Many related registers differ only by numeric suffix. Copy/paste or generation errors in `CU0`-`CU13`, `SQ0`-`SQ8`, `UTCL2_ROUTER0`-`9`, and repeated stall-pattern registers would compile normally but misaddress one hardware lane/block.
- Packed fields leave unused gaps. For example PCC reincrement fields are 3-bit values spaced every 4 bits, and decrement fields are 5-bit values spaced every 8 bits; ad hoc packing code can accidentally write reserved bits.
- High-bit and full-width masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL` should be handled with unsigned register arithmetic to avoid sign-extension or truncation bugs.
- Fields named `UNUSED`, `OVRRD_*`, `FLUSH`, `ACK`, `ERROR`, or `KILL` can have side effects or reserved-bit requirements not visible in this header.
- `TTMP2` is absent from the visible TTMP sequence. That may be intentional hardware layout or a definition located outside this chunk, but code assuming a dense TTMP0-15 macro set should verify against the full file.
- KFD interrupt code duplicates some SQ interrupt word definitions locally. Divergence between generated masks here and local copies in interrupt-processing code would be hard to catch at compile time.

## Unresolved Cross-Chunk References

- The immediately preceding chunk contains the start of `GC_CAC_ACC_SPI1` and earlier CAC accumulator families such as `GDS`, `IA`, `LDS`, `PA`, `PC`, `SC`, and `SPI0`.
- The full context for the larger `GC_CAC_*` block, including its address-block comment and any initial control registers, is outside this chunk.
- Matching register offsets for every macro in this range live outside this file in `gc_9_4_2_offset.h`.
- Actual consumers and sequencing for CAC, SE CAC indirect access, SQ wave debug reads, and interrupt handling are outside this generated header.
- The file ends in this chunk, so no later register definitions are omitted after line 33003.

