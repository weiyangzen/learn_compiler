# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_219cf95b4e43_0001: lines 1-2338
- chunk_ea96e2d935fe_0002: lines 2339-4778
- chunk_91aa9d256060_0003: lines 4779-7158
- chunk_8447d2ed7eb3_0004: lines 7159-9630
- chunk_fc0874f12a47_0005: lines 9631-9790

## Synthesized Findings

### chunk_219cf95b4e43_0001 lines 1-2338

# Chunk Research: chunk_219cf95b4e43_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 1-2338

## Scope and Role

This chunk is the opening portion of the AMDGPU MMHUB 9.1 register shift/mask header. It contains the license block, include guard `_mmhub_9_1_SH_MASK_HEADER`, and most of the first address block, `mmhub_dagbdec`, through `DAGB0_WR_VC7_CNTL`.

The file is a generated-style hardware register description rather than executable C. Its public surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants define bit positions and bit masks for MMHUB DAGB read/write client arbitration, virtual-channel control, credit control, clock-gating override, pending-status, and write-data arbitration registers.

## Visible APIs and Constants

- The visible API is macro-only. There are no functions, structs, enums, static data, or inline helpers in this range.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI31` define identical per-read-client fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side global DAGB controls include `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, output max-burst/lazy-timer registers, read clock-control registers, and address-DAGB per-client max-burst/lazy-timer registers.
- `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL` define per-read-virtual-channel fields for `STOR_CREDIT`, `EA_CREDIT`, max/min bandwidth controls, OSD limiting, and max OSD.
- `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, and the `DAGB0_RDCLI_*_PENDING` registers expose pool credits, client IDs, TLB credits, and full-width pending/busy bitmaps.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI31` mirror the read-client macro pattern for write clients.
- Write-side DAGB controls include `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write output max-burst/lazy-timer registers, write clock-control registers, write-address per-client max-burst/lazy-timer registers, `DAGB0_WR_DATA_DAGB`, and write-data per-client max-burst/lazy-timer registers.
- `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL` define the visible write virtual-channel credit, bandwidth, and OSD fields. The chunk ends immediately after the `DAGB0_WR_VC7_CNTL__MAX_OSD_MASK` macro.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- Lines 21-22 begin `_mmhub_9_1_SH_MASK_HEADER`.
- The matching `#endif` is outside this chunk near the end of the full file.

Consumers use these definitions by including this header and the matching offset header, then composing register values with the standard shift/mask idiom: clear a field with `*_MASK`, shift a value by `*__SHIFT`, and OR it into a register write. Read paths use the same masks and shifts to extract field values from MMIO register reads.

## State and Data Model

- This chunk models hardware register layout, not software-owned mutable state.
- State represented by the macros includes DAGB client-to-virtual-channel assignment, urgency thresholds, bandwidth windows and limits, OSD limits, storage/EA/TLB credit pools, GMI level/burst/lazy timing, clock-gating timing and override bits, and pending/busy bitmaps.
- The per-client macros are regular and index-based: 32 read clients and 32 write clients, with packed groups of eight clients in `MAX_BURST[0-3]` and `LAZY_TIMER[0-3]` registers.
- The per-VC macros are regular for eight virtual channels, each with storage credit, EA credit, max/min bandwidth controls, OSD limiter enable, and max OSD fields.
- Mask constants use an `L` suffix and are intended as 32-bit register masks even when the C type of `long` is wider on the build host.

## Dependencies

- The constants depend on the hardware register addresses supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h`; this chunk only defines bit layout within registers.
- In-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`, both of which include the MMHUB 9.1 offset and shift/mask headers.
- The macro naming convention matches other AMDGPU generated headers such as `mmhub_2_0_0_sh_mask.h`, `mmhub_3_0_1_sh_mask.h`, and `mmhub_3_0_2_sh_mask.h`, allowing common register-access helper macros elsewhere in the driver to work across ASIC generations.
- Correct use depends on AMDGPU MMIO helpers and register-address macros outside this file. This header does not provide read/write APIs, validation, field packing helpers, or register reset/default values.

## Risks and Invariants

- The macros are hardware ABI. Any shift or mask change can silently program the wrong DAGB arbitration, credit, clock-gating, or pending-status field.
- The repeated `RDCLI` and `WRCLI` definitions are intentionally identical across clients. Manual edits risk introducing one-off field drift that would be hard to spot in review.
- The read and write halves mostly mirror each other, but the line range is not a semantic module boundary; later write-side miscellaneous, credit, pending, delay, perf, and reserve definitions continue after this chunk.
- A mask without the matching shift, or a shift without the matching mask, would break downstream field composition. In this chunk the visible register groups follow paired `__SHIFT` and `_MASK` definitions.
- Full-width busy masks such as `DAGB0_RDCLI_*_PENDING__BUSY_MASK` cover all 32 bits. Code using signed intermediate types could mis-handle `0xFFFFFFFFL` on some host configurations if it assumes a signed 32-bit value.
- Because this is a preprocessor header, duplicate macro names from including multiple ASIC-generation headers in one translation unit can collide unless include ordering and ASIC-specific compilation boundaries are maintained.
- The chunk has no local type checking. Invalid field values wider than the mask are only constrained if the caller masks or validates them before a register write.

## Unresolved Cross-Chunk References

- `DAGB0_WR_CNTL_MISC` begins at line 2339, immediately after this chunk. Its fields are outside the requested range and should be covered by the next chunk.
- The include guard closure and later address blocks, including the rest of `mmhub_dagbdec` and subsequent MMHUB blocks, are outside this range.
- Register offsets, reset values, allowed field encodings, and high-level programming sequences are not visible here; they must be resolved from the offset header, AMDGPU register access code, hardware documentation, or later/larger research chunks.
- The actual call sites that write or read these fields are outside this header. This chunk can identify the available bit definitions, but not which initialization paths or power-management paths program each DAGB register.


### chunk_ea96e2d935fe_0002 lines 2339-4778

# Chunk Research: chunk_ea96e2d935fe_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 2339-4778

## Scope

This chunk is a generated-style AMD MMHUB 9.1 register field header section. It contains only C preprocessor macros defining bit shifts and masks for hardware register fields. There are no functions, types, executable statements, or local includes in this line range.

The range starts at `DAGB0_WR_CNTL_MISC`, continues through the end of the `DAGB0` write/control/performance/reserved mask block, enters `addressBlock: mmhub_ea_mmeadec`, defines most of the `MMEA0` mask block, and ends partway through `MMEA1_DRAM_RD_CLI2GRP_MAP0`.

## APIs and Definitions

The public surface in this chunk is a large set of `#define` constants using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field, generally expressed as an unsigned long-style hex literal with `L` suffix.

Major register families covered:

- `DAGB0_*`: write-side credits, client pending status, control/misc fields, FIFO and credit fullness, performance counters, and `DAGB0_RESERVE0` through `DAGB0_RESERVE101`.
- `MMEA0_DRAM_*`: DRAM read/write client-to-group maps, group-to-VC maps, lazy timing, CAM control, page burst, priority age/queueing/fixed/urgency/quantum registers.
- `MMEA0_ADDRNORM_*`: base/limit/offset/hole normalization fields, including address-range validity, legacy MMIO hole enable, interleave settings, destination fabric ID, and high-address offset controls.
- `MMEA0_ADDRDEC*`: bank and miscellaneous decode config, DRAM hash controls, harvest enable, chip-select base/mask/config/select, column select, and row/RM select fields for address-decode instances 0 and 1.
- `MMEA0_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst limits, and priority controls including large urgency mask registers for CIDs.
- `MMEA0_SDP_*`: SDP arbitration, final arbitration, DRAM/IO priority, credit limits, tag reserve, VCC/VCD reserve, and request control fields.
- `MMEA0_MISC`, `MMEA0_MISC2`, `MMEA0_LATENCY_SAMPLING`: arbitration behavior, link-manager thresholds, sampler target selection, VC sampling masks, chip-select group swapping, and burst limits.
- `MMEA0_PERFCOUNTER*`: low/high result fields and performance counter config/control fields.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`, `MMEA0_CGTT_CLK_CTRL`, `MMEA0_ERR_STATUS`: error detection/correction counts and modes, DSM single-write/error-injection controls, clock-gating override controls, and SDP response error status.
- `MMEA1_DRAM_RD_CLI2GRP_MAP0`: begins at the end of the chunk but is incomplete here.

## Control Flow

There is no runtime control flow in this chunk. Consumers use these macros in other C sources to construct, mask, shift, read, or write MMHUB register fields. The only logical structure is the generated ordering by register block:

1. Complete `DAGB0` masks.
2. `addressBlock: mmhub_ea_mmeadec` marker.
3. `MMEA0` DRAM, address decode, IO, SDP, misc, perf, EDC/DSM, clock, and error status masks.
4. Start of the next repeated block, `MMEA1`.

## State and Data Model

This header models hardware register state, not software-owned state. Important modeled state includes:

- Credit and pending-state fields for DAGB write/client paths, including storage/EA/IO credits, TLB credits, data burst credits, atomic/OSD credits, FIFO empty/full masks, and busy vectors.
- Virtual-channel and client mapping state, especially `CID*_GROUP`, `GROUP*_VC`, priority, urgency, reserve, and readonly-VC fields.
- Address normalization and decode state: base/limit ranges, interleave geometry, DRAM hole settings, chip-select enables and base addresses, address masks, row/column/bank/RM selectors, and hash/XOR controls.
- Arbitration and QoS state: burst limits, read/write switch behavior, priority modes, age thresholds, queueing behavior, urgency mask fields, and quantum fields.
- Diagnostics and reliability state: performance counter selection/control, latency sampling, EDC count/mode fields, DSM single-write controls, error injection controls, and error status/clear bits.
- Clock/power behavior fields in `MMEA0_CGTT_CLK_CTRL`, including on/off delays and soft override bits.

Reserved DAGB registers are represented as full-width `RESERVE` fields with mask `0xFFFFFFFFL`; these should be treated as opaque unless other chunks or hardware docs provide semantics.

## Dependencies

This chunk depends on external consumers to supply register addresses and access helpers. The names here are masks and shifts only; address constants are expected from companion AMD asic register headers such as offset/address files for `mmhub_9_1`.

Likely consumers include AMDGPU MMHUB setup, memory-system initialization, performance counter code, RAS/EDC handling, and debug tooling that uses the `REG_SET_FIELD`/`REG_GET_FIELD` style macros common in AMD kernel code. Those helpers are not defined in this chunk.

The `MMEA0` and `MMEA1` prefixes indicate repeated hardware instances. Correct use depends on matching these masks with the corresponding instance-specific register addresses from adjacent headers/chunks.

## Risks

- These macros are hardware-contract constants. Any manual edit can silently corrupt register programming, causing memory routing failures, arbitration/QoS regressions, hangs, bad performance counter reads, or broken error handling.
- Several fields are full-width or near-full-width masks (`BUSY`, `RESERVE`, address masks, hash masks). Consumers must avoid assuming signed arithmetic or narrow integer types when combining them.
- Shift/mask pairs must stay synchronized. A wrong shift with a correct-looking mask can produce valid C but invalid hardware writes.
- The chunk includes reserved registers and diagnostic/error-injection controls. Accidentally exposing or programming these outside intended init/debug/RAS paths could destabilize hardware.
- The end of the chunk cuts `MMEA1_DRAM_RD_CLI2GRP_MAP0` mid-register, so generated parsing or documentation merging must combine with the next chunk before treating the `MMEA1` block as complete.

## Unresolved Cross-Chunk References

- Earlier chunks likely contain the beginning of the overall header, include guards, preceding register families, and possibly the start of related `DAGB0` definitions before `DAGB0_WR_CNTL_MISC`.
- Companion offset/address headers are required to map these field masks to actual MMIO register addresses.
- Later chunks are needed for the remainder of `MMEA1_DRAM_RD_CLI2GRP_MAP0` and the rest of the `MMEA1` block.
- Semantics for reserved fields, enumerated field values, reset values, and legal programming sequences are not visible in this chunk.


### chunk_91aa9d256060_0003 lines 4779-7158

# Chunk Research: chunk_91aa9d256060_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 4779-7158

## Scope and Role

This chunk is a generated-style AMD MMHUB 9.1 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for 32-bit MMIO register fields.

The range starts in the tail of `MMEA1_DRAM_RD_CLI2GRP_MAP0`, then covers MMEA1 DRAM arbitration and address-decode fields, MMEA1 IO arbitration and SDP fields, MMEA1 latency/performance/error-injection fields, MMHUB power-control (`PCTL*`) fields, L1 TLB status/performance fields, and the beginning of VM L2 SAW control fields. It ends inside `VM_L2_SAW_CNTL3`, before that register's masks and remaining fields.

This file does not implement executable logic. Its role is to provide symbolic bit positions and masks used by AMDGPU MMHUB code when composing, updating, or decoding register values.

## Visible API Surface

- `MMEA1_DRAM_RD_CLI2GRP_MAP0` tail plus `MMEA1_DRAM_RD_CLI2GRP_MAP1`, `MMEA1_DRAM_WR_CLI2GRP_MAP0`, and `MMEA1_DRAM_WR_CLI2GRP_MAP1` map client IDs (`CID0`-`CID31`) into 2-bit DRAM arbitration groups for read and write traffic.
- `MMEA1_DRAM_RD_GRP2VC_MAP` and `MMEA1_DRAM_WR_GRP2VC_MAP` map four DRAM arbitration groups to 3-bit virtual-channel IDs.
- `MMEA1_DRAM_RD_LAZY` and `MMEA1_DRAM_WR_LAZY` define per-group delay fields.
- `MMEA1_DRAM_RD_CAM_CNTL` and `MMEA1_DRAM_WR_CAM_CNTL` define per-group CAM depth and reorder-limit fields.
- `MMEA1_DRAM_PAGE_BURST`, `MMEA1_DRAM_*_PRI_AGE`, `MMEA1_DRAM_*_PRI_QUEUING`, `MMEA1_DRAM_*_PRI_FIXED`, `MMEA1_DRAM_*_PRI_URGENCY`, and `MMEA1_DRAM_*_PRI_QUANT_PRI1/2/3` define DRAM read/write burst limits and priority-calculation knobs: aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, and quantized-priority thresholds.
- `MMEA1_ADDRNORM_*` registers describe address normalization base, limit, offset, and DRAM-hole controls for two address ranges.
- `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, `MMEA1_ADDRDECDRAM_ADDR_HASH_*`, and `MMEA1_ADDRDECDRAM_HARVEST_ENABLE` expose DRAM/GMI bank masks, channel/rank masks, VCM enables, address-hash XOR controls for banks/PC/CS, and forced bank harvest controls.
- `MMEA1_ADDRDEC0_*` and `MMEA1_ADDRDEC1_*` define two repeated address-decoder instances. Each instance has CS and secondary-CS base-address enables, address masks for CS01/CS23 and SECCS01/SECCS23, address geometry fields, bank/row selectors, column selectors, rank-map selectors, channel-bit selectors, and row-MSB inversion controls.
- `MMEA1_IO_RD_CLI2GRP_MAP0/1` and `MMEA1_IO_WR_CLI2GRP_MAP0/1` mirror the client-to-group mapping model for IO read/write traffic.
- `MMEA1_IO_RD_COMBINE_FLUSH`, `MMEA1_IO_WR_COMBINE_FLUSH`, `MMEA1_IO_GROUP_BURST`, `MMEA1_IO_*_PRI_AGE`, `MMEA1_IO_*_PRI_QUEUING`, `MMEA1_IO_*_PRI_FIXED`, `MMEA1_IO_*_PRI_URGENCY`, `MMEA1_IO_*_PRI_URGENCY_MASK`, and `MMEA1_IO_*_PRI_QUANT_PRI1/2/3` define IO combine-flush timers, group burst limits, group-priority coefficients, urgency modes, per-CID urgency masks, and quantized-priority thresholds.
- `MMEA1_SDP_ARB_DRAM` and `MMEA1_SDP_ARB_FINAL` expose SDP arbitration burst limits, early read/write switching controls, read-only VC selectors, and error response actions.
- `MMEA1_SDP_DRAM_PRIORITY`, `MMEA1_SDP_IO_PRIORITY`, `MMEA1_SDP_CREDITS`, `MMEA1_SDP_TAG_RESERVE0/1`, `MMEA1_SDP_VCC_RESERVE0/1`, `MMEA1_SDP_VCD_RESERVE0/1`, and `MMEA1_SDP_REQ_CNTL` define SDP group priorities, response/tag credit limits, per-VC reserve pools, pass-posted-write overrides, request-chain override, and inner-domain mode.
- `MMEA1_MISC` and `MMEA1_MISC2` define relative-priority arbitration mode bits, RRET swap mode, link-manager thresholds/delays, CS preference/switching controls, CS group swap bits, and CS-group burst limit data fields.
- `MMEA1_LATENCY_SAMPLING` selects sampler sources and transaction types for DRAM/GMI/IO read/write/atomic traffic, plus VC fields for two samplers.
- `MMEA1_PERFCOUNTER_LO`, `MMEA1_PERFCOUNTER_HI`, `MMEA1_PERFCOUNTER0_CFG`, `MMEA1_PERFCOUNTER1_CFG`, and `MMEA1_PERFCOUNTER_RSLT_CNTL` define MMEA1 counter value, compare, event selection, mode, enable, clear, trigger, and stop-on-saturate fields.
- `MMEA1_EDC_CNT` and `MMEA1_EDC_CNT2` expose SEC/DED/SED counters for DRAM, GMI, IO, return-tag, command-memory, data-memory, and page-memory structures.
- `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A` expose diagnostic/error-injection controls for the same internal memories: irritator data, single-write enables, error-inject enables, inject-delay selectors, and a shared inject delay. `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` appear as empty register comments in this range.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, and `MMEA1_ERR_STATUS` define clock-gating override bits, EDC count/propagation/bypass mode bits, SDP read/write response status, data parity error, error clear, and busy-on-error bits.
- The `mmhub_pctldec` address block contains `PCTL_MISC`, deep-sleep masks/overrides, power-gating ignore masks, DAGB masks, and repeated `PCTL0`, `PCTL1`, and `PCTL2` register-engine (`RENG`) control fields. Each `PCTLn` group has RAM index/data, execute controls, miscellaneous lock/idle/low-power bits, register-save ranges, and register-save exclusion sets.
- The `mmhub_l1tlb_vml1dec` block defines `MC_VM_MX_L1_TLB0_STATUS` through `MC_VM_MX_L1_TLB7_STATUS`, each with `BUSY` and `FOUND_PARITY_ERRORS` bits.
- The `mmhub_l1tlb_vml1pldec` and `mmhub_l1tlb_vml1prdec` blocks define L1 TLB performance counter configuration, result control, and counter low/high value fields.
- The `mmhub_l1tlb_vmtlspfdec` block begins VM L2 SAW controls. `VM_L2_SAW_CNTL` exposes L2 cache enable, fragment processing, PTE/PDE endian swap modes, PDE0 tag/split modes, LRU update policy, default-page behavior, queue size, fault classification, context identity access, identity fragment size, and cache tag index swap fields. `VM_L2_SAW_CNTL2` exposes L1/L2 invalidate controls, invalidate-per-domain disable, bigK cache options, invalidate mode, VMID mode, and PDE cache effective size. `VM_L2_SAW_CNTL3` starts with bank select, update mode, and wildcard reference-value shifts.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select the register address through a companion MMHUB offset/header definition.
2. Compose or isolate a field using the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants from this file.
3. Read, write, or update the hardware register through AMDGPU MMIO helpers elsewhere.

The sequencing semantics are hardware-level and only visible through register families. For example, address-decoder setup needs base/mask/config/select registers to agree; TLB invalidation fields in `VM_L2_SAW_CNTL2` depend on L1/L2 cache state configured through `VM_L2_SAW_CNTL`; and EDC/DSM fields likely belong to diagnostic flows where mode, inject-enable, status, and counters are used together.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 32-bit MMIO registers.
- Naming follows the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. A field whose source name already ends in `MASK` produces names such as `CID0_MASK_MASK`.
- Repeated hardware structures are represented by repeated register groups:
  - DRAM and IO read/write client maps for `CID0`-`CID31`.
  - Four arbitration groups for DRAM and IO priority/coefficient registers.
  - Two address normalization windows and two address decoder instances.
  - Primary and secondary chip-select pairs (`CS01`, `CS23`, `SECCS01`, `SECCS23`).
  - Eight L1 TLB status instances and four L1 TLB performance-counter config instances.
  - Three PCTL register-engine/control instances.
- Most fields are packed into 32-bit registers with contiguous masks. Full-width masks such as counter low values, RENG RAM data, and full address masks use `0xFFFFFFFFL` or `0xFFFFFFFEL`.
- Many fields are enable, clear, reset, invalidate, error-inject, or status bits. Their names imply side effects in hardware even though this header only declares constants.

## Dependencies and Integration Points

- This header depends on companion MMHUB 9.1 register offset/address headers for actual MMIO addresses. This chunk only supplies shifts and masks.
- Driver call sites likely combine these definitions with AMDGPU register helper macros for field packing and register read-modify-write operations. Those helpers are outside this chunk.
- The MMEA1 arbitration and SDP constants integrate with MMHUB memory/client request scheduling, virtual-channel mapping, credit reservation, and response handling code.
- The address normalization and address decoder constants integrate with memory topology setup, DRAM/GMI channel/rank/bank selection, hashing, harvesting, and chip-select range programming.
- The latency and performance counter constants integrate with profiling or debug paths that configure selected events, trigger collection, and read result registers.
- EDC and DSM constants integrate with reliability, diagnostics, and error-injection paths. Correct interpretation depends on hardware documentation or consumer code outside this range.
- PCTL constants integrate with power gating, deep sleep, register save/restore, and register-engine microprogram flows.
- L1 TLB and VM L2 SAW constants integrate with VM/TLB cache configuration, invalidation, page-walk behavior, and fault handling.

## Risks and Invariants

- This range begins mid-register. The first visible lines are only the tail masks for `MMEA1_DRAM_RD_CLI2GRP_MAP0`; the matching shifts and lower `CID` masks are in the previous chunk.
- This range ends mid-register. `VM_L2_SAW_CNTL3` has visible shift definitions but no masks in this chunk, so it is incomplete here.
- Because the file encodes hardware bit positions, any one-bit shift or mask error can silently program the wrong field. The risk is high in repeated groups such as `CID0`-`CID31`, `CS01`/`CS23`, `PCTL0`-`PCTL2`, and TLB0-TLB7 where patterns are visually similar.
- `0xFFFFFFFFL`, `0xFFFF0000L`, `0xF0000000L`, and `0x80000000L` constants should be treated as unsigned 32-bit register values by consumers; signed promotion can be surprising in plain C expressions.
- Fields named `CLEAR`, `CLEAR_ALL`, `INVALIDATE_*`, `ENABLE_ERROR_INJECT`, `BYPASS`, `SOFT_OVERRIDE_*`, `FORCE_*`, and `BUSY_ON_ERROR` can have destructive or persistent hardware effects. Consumers must avoid casual read-modify-write sequences that set side-effect bits accidentally.
- Address decoder fields are tightly coupled. Base, mask, geometry, bank/column/row selectors, hash controls, and harvest bits must be programmed consistently or memory addresses can decode incorrectly.
- Priority, credit, VC, and burst-limit fields affect scheduling fairness and forward progress. Invalid combinations could starve traffic classes or violate protocol credit assumptions.
- Empty comments for `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` may be intentional generated placeholders. Tooling should preserve them rather than assuming missing definitions are accidental.

## Unresolved Cross-Chunk References

- The start of `MMEA1_DRAM_RD_CLI2GRP_MAP0` is before line 4779 and is needed for a complete view of the DRAM read client-map register.
- The rest of `VM_L2_SAW_CNTL3` continues after line 7158, including its masks and likely additional L2 cache update fields.
- Companion register address/offset definitions are not in this slice and are needed to map these masks to actual MMIO offsets.
- Consumer code that programs MMEA1 arbitration, address decode, SDP, EDC/DSM, PCTL, L1 TLB, and VM L2 SAW registers is outside this chunk.
- Hardware reset values, legal enumerations for multi-bit fields, write-one-to-clear semantics, and required sequencing constraints are not encoded in this header and must be recovered from adjacent driver code, generated register metadata, or hardware documentation.


### chunk_8447d2ed7eb3_0004 lines 7159-9630

# Chunk Research: chunk_8447d2ed7eb3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 7159-9630

## Scope

This chunk is a generated-style slice of the AMD MMHUB 9.1 register shift/mask header. It is preprocessor data only: no C functions, structs, enums, storage definitions, conditionals, or executable statements appear in the requested range.

The range contains 2,129 `#define` lines: 1,064 `__SHIFT` macros and 1,065 `_MASK` macros. The one-extra mask count is due to the range boundaries: line 7159 begins inside `VM_L2_SAW_CNTL3` after several shift definitions, and line 9630 ends inside `UTCL2_CGTT_CLK_CTRL` before the final masks for that register.

Visible address blocks and boundaries:

- Tail of `mmhub_l1tlb_vmtlspfdec`: remaining `VM_L2_SAW_*` fields, including system/SAW L2 cache control, context0 control, page-table bounds, context-disable bits, and pipe busy status.
- Complete `mmhub_utcl2_atcl2dec`: ATC L2 control, cache data, status/parity, memory low-power, and clock-gating fields.
- Complete `mmhub_utcl2_vml2pfdec`: VM L2 control/status/protection-fault controls, request-fault client grouping, reserved client-ID bank selection, cache parity controls, and clock-gating fields.
- Large `mmhub_utcl2_vml2vcdec` section: VM contexts 0-15, context-disable bits, invalidate-engine semaphores/requests/acks, and per-context page-table base/start/end address fields.
- Complete `mmhub_utcl2_vml2pldec` and `mmhub_utcl2_vml2prdec`: L2 performance counter configuration and result counter fields.
- Start of `mmhub_utcl2_vmsharedhvdec`: VF framebuffer size/offset, IOMMU, MARC, PCIe ATS, and partial UTCL2 clock-gating controls.

## APIs And Data Defined

The public API surface is a macro namespace used by AMD GPU register helper code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field inside a MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- The matching register offsets are not in this file; they come from `mmhub_9_1_offset.h`.

Major macro families in this chunk:

- `VM_L2_SAW_*`: SAW/system-address-window L2 cache controls, context0 protection-fault configuration, context0 page-table base/start/end bounds, per-context disable bits for contexts 0-15, and pipe busy readback.
- `ATC_L2_*`: address translation cache L2 request sizing, cache invalidation mode, cache-data readback fields, ATS request credit/invalidation delay, busy/parity status, memory light-sleep timing, and clock-gating override fields.
- `VM_L2_*`: main VM L2 cache controls, invalidation controls, L2 status/parity status, dummy page fault address/control, protection fault defaults and interrupt/crash behavior, request-fault client-ID grouping, reserved bank-select client IDs, cache parity injection/checking fields, and clock-gating fields.
- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context enable, page-table depth/block size, retry behavior, and default/interrupt enables for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE`: bit-per-context disable controls for VM contexts 0-15.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM`: one-bit invalidate-engine semaphore fields.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ`: per-engine invalidate request fields, including per-VMID invalidate mask, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and clear-protection-fault-status-address request.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK`: invalidate-engine ACK fields for completion polling.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_BASE_ADDR_*`: split low/high page directory entry base fields.
- `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` and `VM_CONTEXT0_PAGE_TABLE_END_ADDR_*` through context 15: split logical page-number bounds for each context.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, plus `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: MMHUB L2 performance counter selection, mode, enable, clear, trigger, saturation behavior, and 48-bit-ish result/compare fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size and offset fields.
- `VM_IOMMU_*`, `MC_VM_MARC_*`, and `VM_PCIE_ATS_CNTL*`: IOMMU enable/performance optimization, four MARC base/reloc/length windows with enable/read-only controls, and PCIe ATS/STU enable fields for PF and VFs 0-15.
- Partial `UTCL2_CGTT_CLK_CTRL`: only `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_OVERRIDE_EXTRA`, and `MGLS_OVERRIDE` fields are fully or partly visible; later masks for soft-stall and soft override are outside the requested line range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is register-map order from generated ASIC metadata:

1. Finish a partially visible `VM_L2_SAW_CNTL3` register, then define SAW L2 context and status registers.
2. Define ATC L2 controls and status.
3. Define VM L2 controls, fault behavior, request-fault grouping, cache parity, and clock gating.
4. Define 16 VM context control registers, context-disable bits, 18 invalidate-engine semaphore/request/ack groups, and context page-table base/start/end registers.
5. Define L2 performance counter configuration/result registers.
6. Begin shared hypervisor/IOMMU/VF/MARC/ATS/UTCL2 control definitions.

Runtime behavior is entirely in consumers that include this header, combine these masks with offsets from `mmhub_9_1_offset.h`, and issue register reads/writes through AMDGPU/DC register helper macros.

## State And Data Effects

This header slice has no direct state effects. It does not touch hardware, allocate memory, mutate driver objects, or perform synchronization.

The constants indirectly define how consuming code mutates MMHUB hardware state. Fields in this chunk can affect:

- VM context enablement, page-table depth/block size, and logical aperture bounds.
- VM fault policy, including interrupt/default behavior, retry/no-retry handling, crash-on-fault bits, and saved fault address clearing.
- L1/L2 TLB and cache invalidation for selected VMIDs and invalidate engines.
- L2/ATC cache update behavior, force-miss/parity injection, busy/parity status interpretation, and power/clock gating.
- Per-VF framebuffer aperture sizing and offsetting for SR-IOV-style virtualization.
- IOMMU, ATS, and MARC address translation/relocation controls.
- Performance counter event selection, triggering, clearing, and result reads.

Because these are bit contracts, a wrong mask or shift can compile cleanly while causing silent writes to adjacent hardware fields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c` includes `mmhub/mmhub_9_1_offset.h` and this `mmhub/mmhub_9_1_sh_mask.h`. In that consumer, the header participates in SOC15 register naming and address/mask availability for the VCN 1.0 stack.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c` includes the same offset and shift/mask headers while building DCN 1.0 resource/register tables.
- The matching offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h`; this chunk does not provide register addresses or base-index values.
- AMDGPU/DC register helper macros such as SOC15 register accessors and DC `SR`/`SRI`-style table constructors depend on exact macro spelling. Token-pasting consumers generally fail at compile time on missing names but cannot detect numerically wrong masks.
- The authoritative source for numeric shifts and masks is external generated ASIC register metadata. This file is a generated output artifact, not a place where higher-level sequencing rules are encoded.

## Risks And Invariants

- Boundary risk at the start: lines 7156-7158 define the first three `VM_L2_SAW_CNTL3` shifts (`BANK_SELECT`, `L2_CACHE_UPDATE_MODE`, and `L2_CACHE_UPDATE_WILDCARD_REFERENCE_VALUE`) outside this chunk, while their masks are inside this chunk. A merged report must combine both sides to fully describe `VM_L2_SAW_CNTL3`.
- Boundary risk at the end: `UTCL2_CGTT_CLK_CTRL__SOFT_STALL_OVERRIDE_MASK` and `UTCL2_CGTT_CLK_CTRL__SOFT_OVERRIDE_MASK` are on lines 9631-9632 outside this chunk, while their shift macros are inside. The next address block starts at line 9635.
- Repetition is a core invariant. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, page-table base/start/end registers, invalidate engines 0-17, VF size/offset registers 0-15, and MARC windows 0-3 are generated repeated layouts. Instance-number drift can compile but program the wrong VM context, engine, VF, or MARC window.
- `__SHIFT` and `_MASK` names must remain paired. A correct field name with a stale numeric value is more dangerous than a missing macro because it can silently modify or read the wrong bit range.
- Invalidation fields require hardware sequencing outside this header: semaphore acquisition, request issue, ACK polling, cache/TLB selection, and clearing fault status must be ordered by consumer code.
- Fault-control fields mix interrupt enables, default behavior, retry behavior, saved-address clearing, and crash policy. A consumer-side misunderstanding can change recoverable VM faults into hangs, lost diagnostics, or GPU resets.
- Address fields are split into low/high registers, with low 32-bit full masks and high logical page-number masks often limited to low nibbles. Width mistakes can truncate page tables or apertures.
- Status and clear fields are not self-describing enough to prove read/write semantics from this header alone. Consumers need hardware docs or established driver code before treating a field as persistent writable state.
- Power and clock-gating controls (`ATC_L2_MISC_CG`, `ATC_L2_CGTT_CLK_CTRL`, `VM_L2_CGTT_CLK_CTRL`, `UTCL2_CGTT_CLK_CTRL`) can interact with idle/busy state. Incorrect use can cause timing-sensitive hangs or missed idle transitions.
- Perf counter fields include `CLEAR`, `ENABLE`, trigger selectors, and saturation behavior. Updating them without preserving unrelated bits can corrupt profiling state for other users.

## Unresolved Cross-Chunk References

- The beginning of `VM_L2_SAW_CNTL3` is before line 7159 and must be merged with this chunk for the full register definition.
- The remainder of `UTCL2_CGTT_CLK_CTRL` is after line 9630, followed by `mmhub_utcl2_vmsharedpfdec` shared PF aperture and system-address registers.
- Earlier chunks contain file-level license/header guard material and the bulk of DAGB, EA, PCTL, L1 TLB, and earlier VMTLSP register definitions.
- Later chunks contain the rest of shared PF MMHUB registers and the file-ending guard close.
- The offset file, default-value file if any, absolute MMIO base mapping, and runtime register programming order are outside this chunk.
- Hardware-level meanings for enumerated field values such as `FLUSH_TYPE`, cache update modes, performance event selectors, ATS `STU`, and page-table depth/block-size encodings are not defined in this macro slice.


### chunk_fc0874f12a47_0005 lines 9631-9790

# Chunk Research: chunk_fc0874f12a47_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 9631-9790

## Scope

This chunk is a generated-style AMDGPU MMHUB 9.1 register bitfield header segment. It contains only C preprocessor `#define` constants for register field shifts and masks, grouped by hardware address-block comments. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this range.

## APIs and Exposed Constants

The public surface is a set of macro constants consumed by driver code that composes, masks, or decodes MMHUB register values.

The chunk begins with two masks for a register whose earlier definitions are outside this range:

- `UTCL2_CGTT_CLK_CTRL__SOFT_STALL_OVERRIDE_MASK`
- `UTCL2_CGTT_CLK_CTRL__SOFT_OVERRIDE_MASK`

The `mmhub_utcl2_vmsharedpfdec` block defines fields for memory-controller and VM shared PF decode registers:

- `MC_VM_NB_MMIOBASE__MMIOBASE_{SHIFT,MASK}` and `MC_VM_NB_MMIOLIMIT__MMIOLIMIT_{SHIFT,MASK}` cover full 32-bit MMIO base/limit fields.
- `MC_VM_NB_PCI_CTRL__MMIOENABLE_{SHIFT,MASK}` exposes bit 23 for MMIO enable.
- `MC_VM_NB_PCI_ARB__VGA_HOLE_{SHIFT,MASK}` exposes bit 3 for VGA-hole handling.
- `MC_VM_NB_TOP_OF_DRAM_SLOT1__TOP_OF_DRAM_{SHIFT,MASK}` and `MC_VM_NB_LOWER_TOP_OF_DRAM2__LOWER_TOM2_{SHIFT,MASK}` expose upper address bits starting at bit 23.
- `MC_VM_NB_LOWER_TOP_OF_DRAM2__ENABLE_{SHIFT,MASK}` exposes bit 0.
- `MC_VM_NB_UPPER_TOP_OF_DRAM2__UPPER_TOM2_{SHIFT,MASK}` exposes a 12-bit upper TOM2 field.
- `MC_VM_FB_OFFSET__FB_OFFSET_{SHIFT,MASK}` exposes a 24-bit framebuffer offset field.
- `MC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_{LSB,MSB}__PHYSICAL_PAGE_NUMBER_{LSB,MSB}_{SHIFT,MASK}` expose default system-aperture page-number pieces.
- `MC_VM_STEERING__DEFAULT_STEERING_{SHIFT,MASK}` exposes a 2-bit steering selector.
- `MC_SHARED_VIRT_RESET_REQ__VF_{SHIFT,MASK}` and `MC_SHARED_VIRT_RESET_REQ__PF_{SHIFT,MASK}` expose virtual-function and physical-function reset request bits.
- `MC_MEM_POWER_LS__LS_SETUP_{SHIFT,MASK}` and `MC_MEM_POWER_LS__LS_HOLD_{SHIFT,MASK}` expose low-power setup/hold timing fields.
- `MC_VM_CACHEABLE_DRAM_ADDRESS_{START,END}__ADDRESS_{SHIFT,MASK}` expose 20-bit cacheable DRAM range endpoints.
- `MC_VM_APT_CNTL__FORCE_MTYPE_UC_{SHIFT,MASK}` and `MC_VM_APT_CNTL__DIRECT_SYSTEM_EN_{SHIFT,MASK}` expose APT control flags.
- `MC_VM_LOCAL_HBM_ADDRESS_{START,END}__ADDRESS_{SHIFT,MASK}` and `MC_VM_LOCAL_HBM_ADDRESS_LOCK_CNTL__LOCK_{SHIFT,MASK}` expose local HBM aperture range and lock control fields.

The `mmhub_utcl2_vmsharedvcdec` block defines VM shared VC decode fields:

- `MC_VM_FB_LOCATION_{BASE,TOP}__FB_{BASE,TOP}_{SHIFT,MASK}` expose 24-bit framebuffer location bounds.
- `MC_VM_AGP_{TOP,BOT,BASE}__AGP_{TOP,BOT,BASE}_{SHIFT,MASK}` expose 24-bit AGP aperture bounds.
- `MC_VM_SYSTEM_APERTURE_{LOW,HIGH}_ADDR__LOGICAL_ADDR_{SHIFT,MASK}` expose 30-bit system-aperture logical address bounds.
- `MC_VM_MX_L1_TLB_CNTL__*_{SHIFT,MASK}` exposes L1 TLB enable, system access mode, unmapped-access policy, advanced driver model enable, ECO bits, memory type, and ATC enable fields.

The `mmhub_utcl2_atcl2pfcntrdec` block defines ATC L2 performance counter readback fields:

- `ATC_L2_PERFCOUNTER_LO__COUNTER_LO_{SHIFT,MASK}` exposes the low 32 bits.
- `ATC_L2_PERFCOUNTER_HI__COUNTER_HI_{SHIFT,MASK}` exposes low 16 bits of the high register.
- `ATC_L2_PERFCOUNTER_HI__COMPARE_VALUE_{SHIFT,MASK}` exposes the upper 16-bit compare value.

The `mmhub_utcl2_atcl2pfcntldec` block defines ATC L2 performance counter control fields:

- `ATC_L2_PERFCOUNTER0_CFG__*_{SHIFT,MASK}` and `ATC_L2_PERFCOUNTER1_CFG__*_{SHIFT,MASK}` define identical selector range, mode, enable, and clear fields for counters 0 and 1.
- `ATC_L2_PERFCOUNTER_RSLT_CNTL__*_{SHIFT,MASK}` defines result-control fields for counter selection, start/stop triggers, enable-any, clear-all, and stop-all-on-saturate behavior.

## Control Flow

There is no executable control flow. The only preprocessor control token in this range is the final `#endif` at line 9790, which closes a conditional or include guard opened before this chunk.

## State and Data Model

This chunk models hardware register layout as compile-time constants. The state represented is external hardware state in MMHUB/UTCL2/ATC registers, not software-owned variables.

Each register field generally has a `__SHIFT` macro for the bit offset and a `__MASK` macro for the positioned bitmask. Downstream code is expected to use these pairs when constructing or extracting register values. Multi-bit fields include full-width masks such as `0xFFFFFFFFL`, address masks such as `0x00FFFFFFL` or `0x3FFFFFFFL`, and narrow control-bit masks such as `0x00000001L`.

## Dependencies

The chunk depends on the naming and register-address macros defined elsewhere in the AMDGPU ASIC register headers. This file provides field masks only; register offsets and instance addressing are expected to come from companion headers such as the matching `mmhub_9_1_offset.h` or earlier/later regions of the same generated header set.

Consumers depend on these macro names being stable and aligned with the hardware specification. Any mismatch between `_SHIFT` and `_MASK` values would propagate into register writes and reads without type checking.

## Risks

The primary risk is silent hardware misconfiguration if generated constants are wrong or paired with the wrong register offset. Since these are raw macros, the compiler cannot validate that a field mask belongs to the register being accessed.

Several fields encode memory aperture, framebuffer, DRAM, HBM, and virtual-reset behavior. Incorrect use in callers could affect GPU memory visibility, address translation, virtualization reset signaling, or performance-counter configuration.

The `L` suffix makes the constants C long literals. On supported kernel builds this is conventional, but consumers should still avoid assumptions about signed arithmetic and should use unsigned register-value types where practical.

## Unresolved Cross-Chunk References

Lines 9631-9632 continue the `UTCL2_CGTT_CLK_CTRL` field list from the preceding chunk; the corresponding register comment and shift definitions are not visible here.

Line 9790 closes a preprocessor conditional opened before this chunk, likely the file include guard. The opening `#ifndef`/`#define` pair is outside this range.

No direct consumers of these macros are visible in this chunk. Driver code that programs MMHUB VM apertures, L1 TLB control, virtualization reset requests, or ATC L2 performance counters must be inspected in other files to establish runtime behavior.

