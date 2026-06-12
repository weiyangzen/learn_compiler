# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3a61cb4d77d8_0001: lines 1-2368
- chunk_ae19bf372381_0002: lines 2369-4745
- chunk_39a92c32b64d_0003: lines 4746-7097
- chunk_d585d0f90394_0004: lines 7098-9515
- chunk_e617fa04b7d1_0005: lines 9516-10265

## Synthesized Findings

### chunk_3a61cb4d77d8_0001 lines 1-2368

# Chunk Research: chunk_3a61cb4d77d8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the opening slice of the generated AMD MMHUB 9.3.0 shift/mask header for the `mmhub_dagbdec` address block. It begins with the AMD MIT-style license, opens the `_mmhub_9_3_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover all `DAGB0` read-side and write-side client, virtual-channel, credit, pending, miscellaneous, FIFO, performance-counter, and reserve fields, then continue into the start of `DAGB1` read-side fields through the first two mask definitions of `DAGB1_RD_CNTL_MISC`. The full file has 10,265 lines, so this chunk is not a complete standalone header.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,179 visible `#define` lines: 1,091 `__SHIFT` macros, 1,088 `_MASK` macros, plus the include guard macro. The shift/mask imbalance is caused by the chunk ending inside `DAGB1_RD_CNTL_MISC`, after two masks but before the remaining masks.
- All visible constants are integer literals, mostly 32-bit mask values with an `L` suffix. Consumers use the shifts and masks when composing, extracting, or updating fields in MMIO register values.
- Repeated client-control register shapes appear for `DAGB0_RDCLI0` through `DAGB0_RDCLI15`, `DAGB0_WRCLI0` through `DAGB0_WRCLI15`, and `DAGB1_RDCLI0` through `DAGB1_RDCLI15`. These expose fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read/write global DAGB control registers define scheduling and credit fields: `SCLK_FREQ`, bandwidth windows, I/O level override/compliance, shared VC count, GMI `EA_CREDIT`, GMI `LEVEL`, `MAX_BURST`, `LAZY_TIMER`, DAGB enable, jump-ahead, self-init disable, and `WHOAMI`.
- Output, address, and data DAGB burst/timer packing registers expose per-VC or per-client 4-bit nibbles: `VC0` through `VC7` and `CLIENT0` through `CLIENT15`.
- Clock-gating and light-sleep control registers appear for read and write paths: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB0_ATCVM_WR_CGTT_CLK_CTRL`. Their fields cover `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits.
- Virtual-channel control registers `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL`, and `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC7_CNTL` define storage/EA credit, bandwidth limiter, and outstanding request fields.
- Pending and status registers expose full-width or packed busy/full/empty state: `RDCLI_*_PENDING`, `WRCLI_*_PENDING`, `WRCLI_DBUS_*_PENDING`, `FIFO_EMPTY`, `FIFO_FULL`, `WR_CREDITS_FULL`, and `RD_CREDITS_FULL`.
- `DAGB0_CNTL_MISC` and `DAGB0_CNTL_MISC2` expose VC remap, bandwidth timing, urgency boost/halt, clock-gating disable, EA busy disable, and swap-control fields.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL` define performance counter value, compare, select, mode, enable, clear, trigger, and saturate-control fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE17` each expose a full-width `RESERVE` field, preserving generated register-map placeholders.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by downstream C code that reads, writes, or updates MMIO registers.

The typical consuming flow is:

1. A MMHUB implementation includes the matching generated offset header and shift/mask header for the ASIC family.
2. Register access macros compute an MMIO address from the offset header, then use these shift/mask macros to isolate or compose a register field.
3. Read-modify-write helpers clear a field with `~FIELD_MASK`, shift the new value by `FIELD__SHIFT`, mask it, and write the updated register value.
4. Status and busy paths test packed mask bits from pending, FIFO, credit, or performance counter registers.

This chunk therefore influences control flow indirectly. An incorrect mask or shift can make later branches observe the wrong hardware state, leave a clock-gating disable bit set, program the wrong VC/credit/bandwidth field, or fail to clear/enable a performance counter.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for MMHUB/DAGB state.
- Consumer-visible state includes client-to-virtual-channel routing, TLB credit checking, urgency thresholds, bandwidth limiters, outstanding request limits, GMI credits, DAGB enable/self-init behavior, per-client burst/lazy-timer settings, VC storage and EA credits, write data credits, miscellaneous write/atomic/OSD credits, FIFO and credit status, clock-gating controls, VC remapping, and DAGB performance counters.
- Many fields are packed into fixed bit positions across repeated instances. The repeated shapes are part of the generated ABI: software may use one macro family as a template for several clients, VCs, or DAGB instances.
- Full-width masks such as pending `BUSY`, performance counter low value, and reserve fields intentionally cover all 32 bits.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`; this shift/mask header does not define register addresses.
- Register access depends on AMDGPU MMIO helpers and generated SoC register macros, typically using `RREG32_SOC15`, `WREG32_SOC15`, or read-modify-write helpers around MMHUB registers.
- Similar MMHUB files for other ASIC generations contain closely related DAGB definitions. Some fields are identical across generations, but variants differ; for example, other MMHUB 3.x/4.x headers use a smaller `DAGB0_RD_CNTL` field set with `VC_ROUNDROBIN_EN`, while this 9.3.0 chunk includes `SCLK_FREQ` and I/O level fields.
- The source tree search did not show a direct textual include of `mmhub_9_3_0_sh_mask.h` in the visible C files, so this header may be generated for ASIC coverage, included indirectly by build-specific generated headers, or unused in this subset.
- Field names are tied to hardware documentation or a register database that is not present in this chunk.

## Risks And Invariants

- The main invariant is exact register-map fidelity. A one-bit shift or mask error can silently program the wrong hardware field.
- Shift and mask macros must remain paired by exact register and field name. The requested range ends inside `DAGB1_RD_CNTL_MISC`, so chunk-local validation must allow its remaining masks to appear in the next chunk.
- Repeated client and VC groups must stay consistent where the hardware layout is repeated. A copy/paste or generator error in one numbered instance would compile but affect only that client or VC.
- Do not infer semantics from identical masks alone. Many registers reuse the same bit layout for different clients, read/write paths, or DAGB instances.
- Full-width status masks such as `0xFFFFFFFFL` are intentional for packed busy bits and should not be narrowed without hardware evidence.
- The `L` suffix and 32-bit mask width matter for C preprocessor arithmetic and read-modify-write expressions. Reformatting should preserve numeric values exactly.
- The include guard is opened here and closed after later chunks. This line range is not syntactically complete if extracted alone.
- Generated reserve macros are still part of the public macro namespace; deleting them can break token-pasting code or out-of-tree users even if in-tree references are not obvious.

## Unresolved Cross-Chunk References

- `DAGB1_RD_CNTL_MISC` starts at line 2360 and continues past this chunk. Lines 2369-2372 define `IO_EA_CREDIT_MASK`, `STOR_CC_LEGACY_MODE_MASK`, `EA_CC_LEGACY_MODE_MASK`, and `UTCL2_CID_MASK`.
- Later chunks contain `DAGB1_RD_TLB_CREDIT`, `DAGB1_RDCLI_*_PENDING`, the `DAGB1` write-side blocks, additional DAGB instances, and the closing `#endif`.
- Absolute register addresses and base indexes are unresolved here and must be taken from `mmhub_9_3_0_offset.h` and the SOC15 register access layer.
- Runtime behavior is unresolved in this chunk because the C code that programs MMHUB/DAGB registers is outside this header.
- The authoritative generation source for MMHUB 9.3.0 field layouts is not visible, so the reason for ASIC-specific differences from neighboring MMHUB headers remains external.


### chunk_ae19bf372381_0002 lines 2369-4745

# Chunk Research: chunk_ae19bf372381_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 2369-4745

## Scope

This chunk is a generated MMHUB 9.3.0 shift/mask header slice. It is data-only preprocessor content: 2,174 visible `#define` lines and no functions, structs, enums, inline helpers, or executable C statements.

The range starts inside the tail of `DAGB1_RD_CNTL_MISC`, continues through the `DAGB1` read/write DAGB decoder field definitions, enters the `mmhub_ea_mmeadec` address block at `MMEA0`, and ends inside `MMEA0_IO_WR_PRI_URGENCY_MASK`. The visible macros define bit shifts and bit masks for register fields; register offsets and base indexes live in matching offset headers outside this chunk.

## APIs And Data Defined

- The exported API is a large set of C preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros hold field lsb positions, usually as small hexadecimal constants such as `0x0`, `0x5`, `0x1f`.
- Mask macros hold the corresponding field masks with `L` suffixes, including full-width masks such as `0xFFFFFFFFL`.
- `DAGB1` coverage includes read TLB credits, read pending status registers, write client controls `DAGB1_WRCLI0` through `DAGB1_WRCLI15`, write global controls, GMI/write address/write data controls, output/client/VC max burst and lazy timer fields, clock-gating controls, credit pools, data/misc credits, pending-status bitmaps, FIFO/credit fullness status, performance counters, and reserve registers.
- `DAGB1_WRCLI*` registers repeat a common per-client field layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL` repeat a virtual-channel credit and limiter layout: storage credit, EA credit, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD.
- `DAGB1_*_CGTT_CLK_CTRL` definitions cover clock-gating timing and override bits for write, L1 TLB write, and ATC VM write paths.
- `MMEA0_DRAM_*` coverage includes DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation timing, CAM controls, page burst controls, group priority age/queue/fixed/urgency coefficients, and quantum-priority threshold registers.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*` coverage defines address normalization, DRAM hole control, bank/channel/chip-select/rank-mask selection, address hash, harvest enable, two address decoder instances (`ADDRDEC0` and `ADDRDEC1`), chip-select base/mask/config/select fields, column select fields, and rank-mask select fields.
- `MMEA0_IO_*` coverage includes IO read/write client-to-group maps, combine-flush timers, group burst limits, read/write priority age/queue/fixed/urgency coefficients, and urgency mask bits for client IDs.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed at compile time by MMHUB/GMC code that reads, writes, or updates hardware registers through generated register names.

The implied consuming flow is:

1. A source file includes the MMHUB 9.3.0 offset and shift/mask headers.
2. Register-access helpers select a register offset from the matching `mmhub_9_3_0_offset.h` constants.
3. Field helpers use the `__SHIFT` and `_MASK` constants from this header to pack, mask, extract, or update individual bitfields.
4. The resulting values are sent through MMIO register read/write/update paths.

Incorrect constants here do not alter C branch structure directly, but they can change hardware behavior by causing consumers to program the wrong bits within a valid register.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes by itself.
- Consumer-visible state is hardware register state in MMHUB DAGB and MMEA blocks.
- `DAGB1` fields affect arbitration and flow-control state: virtual-channel assignment, read/write credit accounting, bandwidth windows, urgency thresholds, OSD limiting, lazy timers, max burst limits, clock gating, pending/busy status reporting, FIFO/credit fullness status, and performance counter configuration/results.
- `MMEA0_DRAM_*` and `MMEA0_IO_*` fields affect memory-client grouping, group-to-virtual-channel mapping, request accumulation/flush behavior, priority aging/queuing/fixed/urgency policy, and per-client urgency masks.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*` fields describe physical address normalization and DRAM decode state: address ranges, fabric destination, interleave configuration, DRAM hole handling, bank/channel/chip-select/rank-mask interpretation, column selection, row selection, hashing, and harvest overrides.
- Full-width `BUSY`, `RESERVE`, and counter masks indicate registers that are treated as packed bitmap/status or raw value fields by consumers.

## Dependencies

- This header is guarded by `_mmhub_9_3_0_SH_MASK_HEADER`, opened earlier in the file and closed later outside this chunk.
- The matching register-offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`; this chunk only defines field positions and masks.
- Consumers typically include this generated header indirectly through MMHUB/GMC implementation code and use AMD register helper macros such as SOC15-style read/write/update helpers.
- Nearby MMHUB variants such as `mmhub_2_0_0_sh_mask.h` contain closely related `MMEA0_ADDRDEC*` field layouts, but this file is the MMHUB 9.3.0 contract and should not be mechanically substituted with another ASIC version.
- A repository search did not show direct textual inclusion of `mmhub_9_3_0_sh_mask.h` in the visible source subset, but related DAGB fields such as `DAGB1_WRCLI*` are consumed by MMHUB/GMC code paths in other ASIC versions and by golden register settings.

## Risks And Invariants

- The core invariant is exact generated bitfield fidelity. A one-bit shift or mask error can silently program the wrong hardware field.
- Every field normally appears as a paired `__SHIFT` and `_MASK` macro. Chunk-local validation must account for the requested range starting and ending inside register blocks.
- Repeated register families must keep identical field layouts where intended: `DAGB1_WRCLI0..15`, `DAGB1_WR_VC0..7`, read/write DRAM priority groups, read/write IO priority groups, and `ADDRDEC0`/`ADDRDEC1`.
- `CID0..CID31` fields use dense one-bit or two-bit packing patterns. Off-by-one mistakes in these series would compile cleanly but route or mask the wrong client.
- Several masks intentionally cover high bits or the whole 32-bit register, for example `0xFFFFFFFFL`, `0xFFFFF000L`, and `0x80000000L`; signedness assumptions in consumers should treat these as register-width bit patterns.
- Address decode fields are high risk because they describe memory topology. Bad base, mask, select, hash, or interleave field definitions can cause incorrect memory routing rather than an obvious compile failure.
- Reserve registers are still part of the macro API. Removing or renaming them can break token-pasting users even if they look semantically inert.
- Manual edits to generated headers risk divergence from the ASIC register database; regeneration or cross-checking against the source register spec is safer than hand modification.

## Unresolved Cross-Chunk References

- Lines before 2369 contain the start of `DAGB1_RD_CNTL_MISC`, including its shift definitions and first masks. This chunk starts at the remaining masks for that register.
- Lines before this range also contain earlier `DAGB1` read-side virtual-channel/client definitions and all earlier `DAGB0` definitions, which are needed to compare read/write symmetry across DAGB instances.
- Lines after 4745 contain the remaining `MMEA0_IO_WR_PRI_URGENCY_MASK__CID6..CID31_MASK_MASK` macros and the subsequent IO quantum-priority registers.
- Register offsets, base indexes, and absolute address calculation are outside this chunk in matching offset/base headers and SOC15 register infrastructure.
- The actual code paths that program these fields are outside this chunk, so runtime sequencing requirements, reset defaults, and safe update ordering cannot be established from this range alone.


### chunk_39a92c32b64d_0003 lines 4746-7097

# Chunk Research: chunk_39a92c32b64d_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 4746-7097

## Scope

This chunk is a middle slice of the generated-style AMD MMHUB 9.3.0 shift/mask header. It contains only C preprocessor `#define` constants and `//REGISTER` group comments. There are no functions, structs, enums, inline helpers, includes, conditionals, storage definitions, or executable statements in this range.

The visible API surface is 2,178 macro definitions. Each register field is represented by the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk starts inside `MMEA0_IO_WR_PRI_URGENCY_MASK` with the masks for `CID6_MASK` through `CID31_MASK`; the matching comment, shifts, and masks for `CID0_MASK` through `CID5_MASK` are before this range. The chunk ends inside `MMEA1_DSM_CNTL` after the shift definitions through `WRET_TAGMEM_ENABLE_SINGLE_WRITE`; the remaining `MMEA1_DSM_CNTL` GMI shifts and all masks are after this range.

## Register Families

- Lines 4746-4771: tail of `MMEA0_IO_WR_PRI_URGENCY_MASK`, defining client-ID urgency mask bits `CID6_MASK` through `CID31_MASK`.
- Lines 4772-5326: completion of the `MMEA0` block visible in this chunk. This covers IO read/write priority quantum registers, SDP arbitration/final priority/credits/reserve controls, request control, misc arbitration/link-manager fields, latency sampling, performance counters, EDC counters, DSM controls, CGTT clock control, EDC mode, error status, and miscellaneous response-order fields.
- Lines 5327-5703: `MMEA1` DRAM client grouping, VC mapping, lazy-response controls, CAM controls, page burst, priority aging/queuing/fixed/urgency, and read/write priority quantum registers.
- Lines 5704-6324: `MMEA1` address normalization and DRAM address decode fields. This includes base/limit/offset/hole/trichannel configuration, bank and misc address-decoder settings, address hash fields, harvest enablement, and repeated address decode instances `ADDRDEC0` and `ADDRDEC1` for base, mask, config, select, column-select, and row-map select fields.
- Lines 6325-6771: `MMEA1` IO client grouping, combine flush, group burst, priority aging/queuing/fixed/urgency, urgency masks, and IO read/write priority quantum registers.
- Lines 6772-7097: `MMEA1` SDP arbitration/final priority/credits/reserve controls, request control, misc fields, latency sampling, performance counters, EDC counters, EDC counter 2, and the beginning of `MMEA1_DSM_CNTL`.

## APIs And Exports

The exported API is the macro namespace for MMHUB MMEA register field encoding. These macros are intended for low-level AMDGPU code that constructs, masks, shifts, or decodes MMIO register values. This header does not provide register offsets; it only defines field layouts.

Important groups in this chunk:

- `MMEA0_IO_RD_PRI_QUANT_PRI[1-3]` and `MMEA0_IO_WR_PRI_QUANT_PRI[1-3]`: four 8-bit `GROUP[0-3]_THRESHOLD` fields per register.
- `MMEA0_SDP_*` and `MMEA1_SDP_*`: SDP arbiter burst limits, final arbiter read-only VC selection, error/halt request behavior, DRAM/IO group priorities, tag/response credit limits, tag reserves, VCC/VCD reserves, and request pass-through/domain-mode controls.
- `MMEA0_MISC` and `MMEA1_MISC`: relative priority mode bits for DRAM/GMI/IO read/write arbiters, RRET swap mode, early SDP original data, link-manager dynamic/halt/reconnect/idle thresholds, midchain/last chip-select favoring, and write-to-read chip-select switching.
- `MMEA0_LATENCY_SAMPLING` and `MMEA1_LATENCY_SAMPLING`: sampler selectors for DRAM/GMI/IO, read/write/atomic traffic type, and per-sampler VC fields.
- `MMEA[0-1]_PERFCOUNTER_*`: low/high counter fields, compare value, per-counter event select ranges, mode, enable, clear, and result-control triggers.
- `MMEA[0-1]_EDC_CNT` and `MMEA[0-1]_EDC_CNT2`: compact 2-bit error counters for DRAM/GMI read command memory, write command/data memory, RRET/WRET tag memory, page memory, and IO command/data memory.
- `MMEA0_DSM_CNTL*`: DSM irritator data and single-write enable controls split across base, A, B, CNTL2, CNTL2A, and CNTL2B registers.
- `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_ERR_STATUS`, and `MMEA0_MISC2`: clock-gating overrides, EDC mode/enables, error status flags, response-order disablement, timeout, and reorder-discard tuning.
- `MMEA1_DRAM_*`: client-to-group maps for CIDs 0-31, group-to-VC maps, lazy response countdown/enablement, CAM combine and reorder controls, page burst settings, and per-group DRAM priority controls.
- `MMEA1_ADDRNORM*` and `MMEA1_ADDRDEC*`: DRAM address base/limit/offset normalization, hole/trichannel settings, address decoder bank/misc/hash/harvest settings, and duplicated decoder instance fields for chip-select base, mask, config, address/column selection, and row-map selection.
- `MMEA1_IO_*`: IO client-to-group maps, combine flush masks, group burst controls, priority aging/queuing/fixed/urgency fields, per-CID urgency masks, and priority quantum thresholds.

Several fields legitimately include repeated `MASK` tokens, such as `CID6_MASK_MASK`, because the hardware field name itself contains `MASK`; parsers must not collapse these names by blindly stripping suffixes.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. The range continues a `MMEA0` IO urgency-mask register started in the previous chunk.
2. It completes the visible `MMEA0` arbitration, SDP, performance, error, DSM, clock, and misc field definitions.
3. It starts the `MMEA1` mirror block with DRAM grouping/priority and address decode definitions.
4. It moves through `MMEA1` IO grouping/priority and SDP/performance/error definitions.
5. It stops in the middle of the `MMEA1_DSM_CNTL` field list.

Runtime sequencing, locking, polling, and read-modify-write behavior live in consumers outside this generated header. Downstream code is expected to pair a field's `_MASK` macro with its matching `__SHIFT` macro when packing or decoding register values.

## State And Data Model

This header does not store mutable software state. It models MMHUB MMEA hardware register layout as compile-time constants.

The represented hardware state includes:

- Per-client priority and urgency policy for DRAM and IO traffic, including client-to-group mapping, group-to-VC mapping, aging thresholds, queuing thresholds, fixed priorities, urgency levels, urgency masks, and priority quantum thresholds.
- Address normalization and DRAM address-decoder state for base/limit windows, offsets, address holes, trichannel mapping, bank selection, hashing, harvesting, chip-select base/masks, address selection, column selection, and row-map selection.
- SDP arbitration and credit state for DRAM, GMI, and IO burst limits, read-only VC selection, error/halt request policy, group priority, tag limits, response credits, and per-VC tag/VCC/VCD reserves.
- Performance and diagnostic state, including latency sampler filters, event-selection counters, result-control triggers, EDC counters/modes, error flags, DSM irritator controls, and clock-gating override fields.
- Miscellaneous arbiter/link-manager state such as relative priority mode, response swap/original-data settings, reconnect/idle/halt thresholds, chip-select favoritism, and response ordering/reorder timeout tuning.

Repeated register families encode positional hardware structure. Client maps use `CID0` through `CID31` fields, priority registers use `GROUP0` through `GROUP3`, VC reserve registers use `VC0` through `VC7`, address decoder instances repeat for `ADDRDEC0` and `ADDRDEC1`, and chip-select fields repeat across primary and secondary chip-selects.

## Dependencies And Integration Points

Direct dependencies are limited to the C preprocessor and the surrounding header context opened outside this chunk. Practical integration points are external:

- Matching MMHUB 9.3.0 register offset/address headers are required to locate the MMIO registers named here.
- AMDGPU register helper macros and functions consume these constants for field insertion, extraction, and read-modify-write operations.
- MMHUB initialization, memory routing, address decoding, arbitration/QoS, diagnostics, performance monitoring, EDC handling, and clock/power-management code depend on the exact bit positions matching the ASIC register database.
- Generated tooling must preserve the exact macro names, including duplicated suffix tokens such as `_MASK_MASK`, and must keep each `_MASK` and `__SHIFT` pair synchronized.

No local include directives, type declarations, or call sites are visible in the chunk.

## Risks And Invariants

- Boundary truncation: `MMEA0_IO_WR_PRI_URGENCY_MASK` is incomplete at the start of this chunk, and `MMEA1_DSM_CNTL` is incomplete at the end.
- Mask/shift pairing is the core invariant. A wrong pair can compile cleanly while programming or decoding the wrong hardware bits.
- Repeated-family drift is hard to audit by eye. `MMEA0` and `MMEA1`, DRAM and IO, read and write, `ADDRDEC0` and `ADDRDEC1`, and primary versus secondary chip-select groups are similar but not interchangeable.
- Generated-header edits are high risk. These constants likely come from an ASIC register database; hand edits or regeneration from the wrong source can break memory routing, QoS, error handling, or diagnostics without causing C build failures.
- Full-width and packed fields require careful handling. Counters and address/hash/config payloads may use wide masks, while EDC counters pack many 2-bit fields into one register.
- Field names containing `MASK` are not typos. Tools that infer field names by suffix stripping can mis-handle macros such as `MMEA1_IO_RD_PRI_URGENCY_MASK__CID31_MASK_MASK`.
- This chunk alone cannot establish reset values, legal value ranges, required write ordering, or whether reserved bits must be preserved; those constraints must be checked against hardware documentation or driver call sites.

## Unresolved Cross-Chunk References

- Lines before 4746 contain the `MMEA0_IO_WR_PRI_URGENCY_MASK` group comment, all `CID*_MASK__SHIFT` definitions, and masks for `CID0_MASK` through `CID5_MASK`.
- Lines after 7097 contain the rest of `MMEA1_DSM_CNTL`, including GMI DSM shift fields and the mask definitions for the register.
- Earlier chunks contain the file header, include guard opening, and preceding MMHUB 9.3.0 register-field families.
- Later chunks contain the continuation of `MMEA1` diagnostic/control field definitions and the eventual header guard close.
- Register offsets, reset/default values, and generated-source metadata are outside this `*_sh_mask.h` line range.
- Driver consumers that perform actual MMIO reads/writes, enforce ordering, handle locking, or interpret error/performance counters are outside this chunk.


### chunk_d585d0f90394_0004 lines 7098-9515

# Chunk Research: chunk_d585d0f90394_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 7098-9515

## Scope

This chunk is a generated AMD MMHUB 9.3.0 register bitfield header segment. It contains C preprocessor constants only: `#define` shift positions and masks for MMHUB DSM, power-control, L1/L2 translation, VM context, invalidate-engine, and page-table address registers. There are no functions, structs, inline helpers, conditionals, or executable control flow in this range.

The range starts mid-register in the tail of `MMEA1_DSM_CNTL` and ends mid-family after `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`, so the source slice is not a complete register catalog by itself.

## APIs And Macros Defined

- Tail of `MMEA1_DSM_CNTL`: remaining shift/mask macros for GMI read/write command/data memory DSM irritator data and single-write controls, plus masks for DRAM read/write, return tag memory, and GMI paths.
- `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A`: bit layouts for DSM page/command/data memory irritator data, single-write enables, error-injection enables, inject-delay selectors, and the shared `INJECT_DELAY` field for `MMEA1_DSM_CNTL2`.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_MISC2`: masks/shifts for clock-gating timing/overrides, EDC mode flags, SDP read/write response error status and clear/busy flags, plus arbitration and priority controls.
- `mmhub_pctldec` block: `PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_DAGB` define deep-sleep, override, ignore, DAGB, idle-threshold, SDP-ack-ignore, and command-status fields.
- Per-PCTL instances `PCTL0`, `PCTL1`, and `PCTL2`: repeated register-engine RAM index/data/execute fields, misc execution controls, state-controller register-save ranges, and exclusion sets.
- `mmhub_l1tlb_vml1dec` and L1 performance blocks: `MC_VM_MX_L1_TLB0_STATUS` through `TLB7_STATUS`, `MC_VM_MX_L1_PERFCOUNTER0_CFG` through `PERFCOUNTER3_CFG`, result controls, and low/high counter result registers.
- `mmhub_utcl2_atcl2dec`: `ATC_L2_CNTL*`, cache-data, status, miscellaneous clock-gating, memory light-sleep, and clock-control macros for ATC L2 translation/cache behavior.
- `mmhub_utcl2_vml2pfdec`: `VM_L2_CNTL*`, status, dummy-page-fault controls/address, protection-fault controls/status/address/default address, identity-aperture and physical-offset registers, MM group real-time class bitmap, reserved-client bank selectors, parity controls, and L2 clock-control macros.
- `mmhub_utcl2_vml2vcdec`: `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_CONTEXTS_DISABLE`, invalidate engine semaphore/request/ack/address-range registers for engines 0-17, page-table base-address registers for VM contexts 0-15, and the beginning of page-table start-address registers for contexts 0 and 1.

These macros are the public compile-time interface of this header. Consumers combine `*_MASK` and `*__SHIFT` constants with register offsets from companion offset headers and low-level register access helpers.

## Control Flow

There is no runtime control flow. The only organization is declarative:

- Comments name hardware registers and address blocks.
- Each field is represented by a shift constant, a mask constant, or both.
- Repeated hardware instances are expanded into distinct macro names rather than generated with C loops or helper macros.

Driver code outside this chunk supplies all sequencing: programming power-gating controls, reading error status, configuring VM context registers, issuing invalidate requests, and polling invalidate acknowledgements.

## State And Data Model

The state represented here is MMHUB hardware register state, not C storage owned by the header.

- `MMEA1_*` fields model DSM/error-injection controls, clock-gating overrides, EDC behavior, SDP error status, and arbitration settings for the MMEA1 path.
- `PCTL_*` fields model MMHUB power-controller state such as deep-sleep eligibility, overrides, DAGB-related power-gating, register save/restore ranges, and register-engine execution controls.
- `MC_VM_MX_L1_*` fields expose L1 TLB status and performance-counter configuration/result registers.
- `ATC_L2_*` fields model ATS/ATC L2 request credits, cache invalidate/update modes, cache data readback fields, parity status, and clock/power settings.
- `VM_L2_*` fields model VM L2 cache enablement, page-table cache policies, fault classification/reporting, dummy/default page handling, identity aperture translation, bank selection, parity injection/checking, and real-time class grouping.
- `VM_CONTEXT*_CNTL` fields repeat the same per-VMID/page-table context controls: context enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_INVALIDATE_ENG*_REQ`, `*_ACK`, `*_SEM`, and `*_ADDR_RANGE_*` fields represent the VM invalidation protocol surface: per-VMID request bitmap, flush type, L2/L1 PTE/PDE invalidation selects, protection-fault-status-address clear, completion acknowledgement, semaphore state, and optional logical-page address range.
- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*` and the visible start-address registers hold split low/high 32-bit page-directory-entry and logical-page-number fields.

## Dependencies

- This header depends only on the C preprocessor and include guards defined elsewhere in the same file. The chunk itself introduces no include directives.
- It is meaningful only with companion MMHUB register offset definitions, especially `mmhub_9_3_0_offset.h`, and with AMDGPU register access code that knows which MMHUB 9.3.0 register instance to read or write.
- Macro naming follows the AMD generated register-header convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The numeric constants assume a 32-bit register field model. Masks use `L` suffixes and are intended to be composed into register values using unsigned integer operations.
- The repository search found this exact MMHUB 9.3.0 header appears isolated to the generated include directory; direct consumers may be generated tables or platform-specific code not in the visible source slice.

## Risks And Invariants

- Because this is generated hardware ABI data, hand edits are risky. A single wrong mask or shift silently programs the wrong hardware bit.
- The chunk begins without the `//MMEA1_DSM_CNTL` register comment and without the earlier `MMEA1_DSM_CNTL` fields. Merged analysis must combine this with the previous chunk before treating that register as complete.
- The chunk ends before the rest of `VM_CONTEXT*_PAGE_TABLE_START_ADDR_*` and likely before page-table end-address or other context address registers. Consumers need the following chunk for the full page-table address programming surface.
- Repeated instances must remain bit-identical where hardware expects symmetry. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, invalidate engines 0-17, and PCTL0-2 groups are easy places for generator or copy/paste drift to hide.
- `*_HI32` fields often expose only high logical/physical page-number bits, while `PAGE_TABLE_BASE_ADDR_HI32` exposes a full 32-bit high page-directory-entry field. Callers must not assume all high halves use the same mask width.
- Some fields are operationally dangerous if misused: DSM error injection, parity force controls, fault-default behavior, protection-fault clearing, invalidate request bits, and clock/power overrides can affect memory correctness or diagnosability.
- `VM_CONTEXTS_DISABLE` uses one bit per context 0-15. Its semantics are inverted relative to `VM_CONTEXT*_CNTL__ENABLE_CONTEXT`, so composed code must avoid treating both as equivalent enable bits.
- Invalidate request and acknowledgement registers are per-engine. Software must use matching `REQ`, `ACK`, `SEM`, and address-range macros for the same engine index.

## Unresolved Cross-Chunk References

- The earlier part of `MMEA1_DSM_CNTL` is before line 7098.
- The file-level include guard, generated-header provenance, and any earlier address blocks are outside this chunk.
- Register offsets, register instance bases, and any SOC-specific accessors for these masks are outside this chunk, likely in companion offset headers and AMDGPU MMHUB/GMC code.
- The continuation of `VM_CONTEXT1_PAGE_TABLE_START_ADDR_*` and subsequent VM context address registers is after line 9515.
- Runtime consumers that decide field values, ordering, locking, polling timeouts, and hardware feature availability are not visible in this declarative header segment.


### chunk_e617fa04b7d1_0005 lines 9516-10265

# Chunk Research: chunk_e617fa04b7d1_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`  
Line range: 9516-10265

## Scope

This chunk is the final segment of the generated AMD MMHUB 9.3.0 shift/mask header. It exports C preprocessor constants for hardware register fields in the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. There are no functions, structs, executable branches, or software-owned data objects in this range.

The visible segment starts in the middle of the VM context page-table range definitions, covers several UTCL2/MMHUB address blocks, and ends with the header guard terminator `#endif`.

## Exported API Surface

The only API surface is compile-time macros consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related generated register-table code. The chunk provides field positions and masks for these visible groups:

- `VM_CONTEXT1_PAGE_TABLE_START_ADDR_HI32` and `VM_CONTEXT2` through `VM_CONTEXT15_PAGE_TABLE_START_ADDR_{LO32,HI32}`: logical page number start-address fields. Low halves expose a 32-bit `LOGICAL_PAGE_NUMBER_LO32`; high halves expose a 4-bit `LOGICAL_PAGE_NUMBER_HI4`.
- `VM_CONTEXT0` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_{LO32,HI32}`: logical page number end-address fields with the same low/full and high/4-bit split.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`: eight L2 performance-counter configuration registers with `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields.
- `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: L2 counter selection, start/stop triggers, global enable/clear/saturate control, low 32-bit result, high 16-bit result, and compare-value fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size and offset fields split into low and high 16-bit halves.
- `VM_IOMMU_MMIO_CNTRL_1`, `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_0` through `_VF_15`: IOMMU enable, performance optimization, MMIO MARC enable, PCIe ATS translation unit size, and PF/VF ATC enable bits.
- `MC_VM_MARC_BASE_{LO,HI}_0` through `_3`, `MC_VM_MARC_RELOC_{LO,HI}_0` through `_3`, and `MC_VM_MARC_LEN_{LO,HI}_0` through `_3`: four MARC windows with base, relocation, length, enable, and readonly fields. Low fields are 4 KiB-aligned at shift `0xc`; high fields are 20-bit extensions.
- `UTCL2_CGTT_CLK_CTRL`: UTCL2 clock-gating timing and soft override fields.
- `MC_SHARED_ACTIVE_FCN_ID`, `MC_VM_XGMI_GPUIOV_ENABLE`, and `MC_SHARED_VIRT_RESET_REQ`: active PF/VF identification, XGMI GPUIOV PF/VF enables, and virtualization reset request bits.
- `MC_VM_NB_*`, `MC_VM_FB_OFFSET`, system aperture default address, cacheable DRAM/local HBM address windows, APT control, XGMI LFB control/size, and NB PCI/MMIO fields under `mmhub_utcl2_vmsharedpfdec`.
- `MC_VM_FB_LOCATION_*`, `MC_VM_AGP_*`, system aperture low/high, and `MC_VM_MX_L1_TLB_CNTL` under `mmhub_utcl2_vmsharedvcdec`.
- `ATC_L2_PERFCOUNTER_LO`, `ATC_L2_PERFCOUNTER_HI`, `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`: ATC L2 performance-counter result and control fields.

## Control Flow

There is no runtime control flow in this header chunk. Its behavior is limited to C preprocessor expansion:

1. A consumer includes the MMHUB 9.3.0 offset and shift/mask headers for a target ASIC register block.
2. The consumer references a register and field through helper macros, for example `REG_SET_FIELD(value, MC_VM_MX_L1_TLB_CNTL, ENABLE_L1_TLB, 1)`.
3. Token-pasting in the register helpers resolves the shift and mask constants from this header, then composes or extracts the requested hardware bitfield at runtime.

The repeated numbered register families are intentionally regular. VM contexts, virtual functions, MARC windows, L2 counters, and ATC counters are modeled as parallel macro sets rather than loops or tables in this file.

## State Represented

The macros describe hardware-visible MMHUB/UTCL2 state:

- VM context aperture state: per-context page-table logical start and end PFNs for contexts 0-15.
- Performance monitoring state: event selectors, selector ranges, modes, enable/clear bits, start/stop triggers, result counter selection, counter low/high values, compare values, and stop-on-saturate behavior for MC VM L2 and ATC L2 counters.
- SR-IOV and virtualization state: per-VF framebuffer size/offset, active VF/PF identification, per-VF and PF XGMI GPUIOV enable flags, and PF/VF reset request bits.
- IOMMU/ATS state: global IOMMU enable, IOMMU performance optimization enable, PCIe ATS STU, PF ATC enable, and per-VF ATC enable.
- MARC remapping state: four base/relocation/length regions with enable and readonly bits on the relocation low registers.
- Address aperture state: MMIO base/limit, framebuffer base/top/offset, AGP top/bottom/base, system aperture low/high/default, cacheable DRAM windows, local HBM windows, and XGMI LFB region/size.
- L1 TLB behavior: enable, system access mode, unmapped aperture behavior, advanced driver model enable, ECO bits, memory type, and ATC enable.
- Power and clock control state: UTCL2 clock-gating delays/overrides and memory power light-sleep setup/hold fields.

## Dependencies and Integration

This file is guarded by `_mmhub_9_3_0_SH_MASK_HEADER` and is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`, which provides the corresponding register address macros. The source-tree search in this subset did not find direct `#include` users of `mmhub_9_3_0_sh_mask.h`; the header appears to be part of the generated ASIC register contract rather than a directly referenced implementation file in the visible subset.

The macro naming and bitfield layout match the broader AMDGPU MMHUB/GFXHUB pattern. Nearby MMHUB implementations such as `mmhub_v1_8.c`, `mmhub_v3_3.c`, `mmhub_v4_1_0.c`, and `mmhub_v9_4.c` use analogous `VM_CONTEXT*_PAGE_TABLE_*` and `MC_VM_MX_L1_TLB_CNTL` fields through register helpers to program GART apertures, VM context ranges, and L1 TLB behavior. This chunk supplies the same kind of constants for the MMHUB 9.3.0 register namespace.

## Risks

- Incorrect shift or mask values would silently program the wrong hardware bits. The highest-risk visible fields are VM context start/end addresses, IOMMU/ATS enables, L1 TLB control, and framebuffer/aperture ranges because they affect address translation and memory access.
- The line range begins after `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` and `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`; whole-family validation for start-address registers requires the previous chunk.
- The file ends in this chunk, so any generated-header syntax issue here, especially around `ATC_L2_PERFCOUNTER_RSLT_CNTL` or the final `#endif`, affects inclusion of the entire header.
- Several masks use full-width or high-bit values such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`. Ad hoc consumers should avoid signed interpretation and use the established register-helper macros.
- Repeated per-context, per-VF, and per-window families can drift if regenerated or manually patched. A missing or renamed numbered macro can break token-pasting consumers even when no ordinary function reference is visible in search results.
- PF/VF control bits, reset request bits, and MARC readonly/enable bits have security and isolation implications in SR-IOV configurations if programmed with the wrong mask.

## Unresolved Cross-Chunk References

- Previous chunk: contains `VM_CONTEXT0_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`, which are needed to complete the visible start-address family.
- Previous chunk: contains the preceding VM context page-table base-address definitions for contexts 0-15; those base fields pair with the start/end range fields in this chunk for full VM context setup.
- Whole-file merge: should reconcile these shift/mask macros with `mmhub_9_3_0_offset.h` register address macros and with the ASIC-specific MMHUB implementation that actually selects MMHUB 9.3.0.
- Whole-repository merge: should determine whether MMHUB 9.3.0 is included indirectly through generated SOC header aggregation outside this subset, since no direct include was found in the searched tree.

