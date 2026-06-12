# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e79e0e7fbfc9_0001: lines 1-2365
- chunk_57d8b079cff9_0002: lines 2366-4719
- chunk_6275adb9a6a3_0003: lines 4720-7079
- chunk_dde6b5611f88_0004: lines 7080-9439
- chunk_8246b6399aad_0005: lines 9440-11794
- chunk_b5654aec7503_0006: lines 11795-14149
- chunk_f9d392392143_0007: lines 14150-16503
- chunk_423f730f8688_0008: lines 16504-18864
- chunk_973fec957f3d_0009: lines 18865-21217
- chunk_241a67dd82fa_0010: lines 21218-23554
- chunk_3679f3feba69_0011: lines 23555-25911
- chunk_2e2c7386cb63_0012: lines 25912-28266
- chunk_e4ed64e880d3_0013: lines 28267-30642
- chunk_218a222ed306_0014: lines 30643-32178

## Synthesized Findings

### chunk_e79e0e7fbfc9_0001 lines 1-2365

# Chunk Research: chunk_e79e0e7fbfc9_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 1-2365

## Scope

This chunk is the opening slice of the generated MMHUB 1.7 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_1_7_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The visible content is data-only preprocessor API. It contains no structs, enums, functions, inline helpers, or executable statements. The chunk covers all of address block `mmhub_dagb_dagbdec0` and the beginning of `mmhub_dagb_dagbdec1`. The requested range ends inside the `DAGB1_RD_VC2_CNTL` field group, so the file and the current register group continue in later chunks.

## APIs And Data Defined

- The exported API is a large set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,178 visible `#define` lines, including the include guard macro. Most register fields appear as pairs: one shift constant and one bit mask constant.
- The register namespace is DAGB-centric. `DAGB0_*` covers the complete first DAGB decoder block, and `DAGB1_*` begins the second decoder block.
- Field masks are 32-bit register masks with an `L` suffix, for example `DAGB0_RDCLI0__VIRT_CHAN_MASK 0x00000007L`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK 0x00000010L`, and `DAGB0_PERFCOUNTER_LO__COUNTER_LO_MASK 0xFFFFFFFFL`.
- Shift constants are hexadecimal bit positions, for example `DAGB0_RDCLI0__MAX_OSD__SHIFT 0x1a` and `DAGB0_RD_CNTL__FIX_JUMP__SHIFT 0x1a`.

Major visible register families include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: read-client arbitration fields for virtual channel selection, TLB-credit checking, high/low urgency thresholds, max/min bandwidth limiters, OSD limiter enable, and max outstanding depth.
- `DAGB0_RD_*` control groups: read-side global DAGB control, GMI control, address DAGB control, output DAGB max burst/lazy timer by VC, clock-gating controls for RD/L1TLB/ATCVM, per-client address DAGB max burst/lazy timers, VC0-VC7 credit/bandwidth/OSD controls, TLB credit, return credit, pending status, and miscellaneous read controls.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: write-client arbitration fields with the same virtual channel, TLB credit, urgency, bandwidth, and OSD-limit shape as the read clients.
- `DAGB0_WR_*` control groups: write-side global control, GMI control, address/data DAGB controls, output DAGB timers, clock-gating controls for WR/L1TLB/ATCVM, per-client max burst/lazy timers, VC0-VC7 write credits, data/misc/OSD/atomic FIFO credits, GPU snoop override bitmaps, pending status, and DBUS pending status.
- `DAGB0_CNTL_MISC` and `DAGB0_CNTL_MISC2`: VC remapping, bandwidth initialization/gap timing, urgency boost/halt, clock-gating disable bits, EA busy-disable bits, swap control, RDRET FIFO controls, and HDP CID fields.
- Error, FIFO, and performance-monitor groups: `DAGB0_FATAL_ERROR_*`, `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, `DAGB0_RD_CREDITS_FULL`, `DAGB0_PERFCOUNTER_*`, and `DAGB0_L1TLB_REG_RW`.
- Reserve groups: `DAGB0_RESERVE1` through `DAGB0_RESERVE4`, each exposing a full-register `RESERVE` field.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI15` and early `DAGB1_RD_*` groups: the second DAGB decoder's read-side definitions mirror the first decoder's read-client and early read-control layout.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by MMIO helper macros and register-table code.

The typical consuming flow is:

1. `mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` for register offsets and this `mmhub/mmhub_1_7_sh_mask.h` header for field positions.
2. Driver code reads a register with helpers such as `RREG32_SOC15()` or `RREG32_SOC15_OFFSET()`.
3. It modifies fields with `REG_SET_FIELD()`, `REG_GET_FIELD()`, direct mask operations, or bitwise checks using the `__SHIFT` and `_MASK` constants from this header.
4. It writes the resulting value back with `WREG32_SOC15()` or related helpers.

Visible examples from the consumer side include medium-grain clock-gating code that reads `regDAGB0_CNTL_MISC2` and applies `DAGB0_CNTL_MISC2__DISABLE_WRREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_WRRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_TLBWR_CG_MASK`, and `DAGB0_CNTL_MISC2__DISABLE_TLBRD_CG_MASK`. The same source also uses DAGB snoop override registers by offset, while the masks in this chunk define those registers as full 32-bit enable bitmaps.

## State And Data Effects

- This chunk has no mutable state and performs no hardware access by itself.
- Its constants define the bit layout of hardware MMIO registers. Consumers use those constants to alter MMHUB state.
- The visible DAGB state domains include read/write client scheduling, virtual-channel routing, urgency thresholds, bandwidth throttling, outstanding request limits, GMI/Ea crediting, TLB and return credits, clock-gating/low-power overrides, snoop override bitmaps, fatal-error capture, FIFO fullness/emptiness visibility, and performance counter selection/control.
- Full-register masks such as the pending `BUSY` fields and snoop override `ENABLE` fields model bitmap state. Consumers must interpret bit positions according to hardware client numbering, not according to field names in this header.
- The `DAGB0_FATAL_ERROR_STATUS*` fields expose captured error metadata: valid bit, CID, address low/high portions, tag, VFID/VF flags, address space, IO/size flags, FED, operation, snoop/invalidate/NACK/read-only/memlog/end-of-packet status.

## Dependencies

- Direct consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header and the matching `mmhub_1_7_offset.h`.
- Matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`; those provide `regDAGB*` register offsets and base-index macros. This chunk only provides field shifts and masks.
- Register access depends on AMDGPU/SOC15 helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, and `SOC15_REG_ENTRY`.
- The include path and IP naming rely on surrounding AMDGPU headers such as `amdgpu.h`, `soc15.h`, `soc15_common.h`, and `mmhub_v1_7.h`.
- Neighbor MMHUB shift/mask headers, including `mmhub_1_0_sh_mask.h`, `mmhub_1_8_0_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and later MMHUB variants, define similar field layouts for other ASIC versions. They are useful comparison points but are separate hardware contracts.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A changed shift or mask can silently program the wrong field in a live hardware register.
- Shift/mask pairs must stay synchronized. If a mask no longer corresponds to its shift and field width, `REG_SET_FIELD`-style updates can corrupt neighboring fields.
- Register-prefix naming is part of the API. Token-pasting field helpers expect exact names such as `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`; renaming a field breaks compilation even if the numeric value is unchanged.
- Many client and VC groups intentionally repeat identical bit layouts across instances. Deduplication or hand refactoring would be risky because the generated macro names are the compatibility layer.
- Full-width masks like `0xFFFFFFFFL` are intentional for bitmap/status registers. Static checks should not treat them as overbroad without register context.
- Some visible consumers operate on related `DAGB0` and `DAGB1` registers together. This chunk contains all `DAGB0_CNTL_MISC2` masks but not the later `DAGB1_CNTL_MISC2` counterpart, so chunk-local analysis cannot validate all paired clock-gating code.
- The header guard opens in this chunk and closes later in the file. This range is not a standalone compilable header.
- The line range ends mid-register group at `DAGB1_RD_VC2_CNTL`; any completeness check must allow that the remaining shift/mask definitions continue in the next chunk.

## Unresolved Cross-Chunk References

- The rest of `DAGB1_RD_VC2_CNTL` after line 2365, and later `DAGB1` read/write, miscellaneous, error, FIFO, performance, reserve, and possible additional address-block definitions, are outside this chunk.
- `DAGB1_CNTL_MISC2` is outside this chunk but is used beside `DAGB0_CNTL_MISC2` by `mmhub_v1_7.c` clock-gating code.
- The closing `#endif` for `_mmhub_1_7_SH_MASK_HEADER` is outside this chunk.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `mmhub_1_7_offset.h` and SOC15 base-address tables.
- Hardware client meanings for bitmaps such as pending `BUSY`, snoop override `ENABLE`, FIFO flags, and credit status are not enumerated in this chunk.
- Runtime sequencing, reset constraints, and allowed values for fields such as credits, bandwidth windows, VC remaps, and performance selector values are defined by hardware documentation or consuming driver code outside this generated mask header.


### chunk_57d8b079cff9_0002 lines 2366-4719

# Chunk Research: chunk_57d8b079cff9_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 2366-4719

## Scope

This chunk is part of a generated AMDGPU MMHUB ASIC register shift/mask header. It contains only C preprocessor constants: `#define` symbols for register field bit shifts and masks. There are no functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The covered range starts in the middle of the `DAGB1_RD_VC1_CNTL` register field definitions and ends in the middle of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`. Within the range, the file transitions from the end of the `mmhub_dagb_dagbdec1` address block to the start of `mmhub_dagb_dagbdec2`.

## API Surface

The "APIs" exposed by this chunk are macro names consumed by AMDGPU register programming code. Each register field has a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: field mask, usually with an `L` suffix.

The chunk contains approximately 2,187 macro definitions: 1,091 shift macros and 1,096 mask macros. These are compile-time constants intended to be combined with the matching register offset definitions from the companion address header, normally `mmhub_1_7_offset.h` or adjacent generated headers.

Important register families exposed in this chunk:

- `DAGB1_RD_VC1_CNTL` tail and full `DAGB1_RD_VC2_CNTL` through `DAGB1_RD_VC7_CNTL`: read virtual-channel credit, bandwidth, and outstanding-request limits.
- `DAGB1_RD_CNTL_MISC`, `DAGB1_RD_TLB_CREDIT`, `DAGB1_RD_RDRET_CREDIT_CNTL`, `DAGB1_RD_RDRET_CREDIT_CNTL2`: read-side pooled credits, TLB credits, and read-return credit partitioning.
- `DAGB1_RDCLI_*_PENDING`: read-client pending bitmaps for ASK, GO, global-send, TLB, OARB, and OSD stages.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: write-client virtual channel, TLB-credit checking, urgency thresholds, bandwidth windows, and OSD limiter fields.
- `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, `DAGB1_WR_ADDR_DAGB`, `DAGB1_WR_DATA_DAGB`: write-side global DAGB control, GMI control, address/data DAGB enablement, jump-ahead, self-init, and `WHOAMI` fields.
- `DAGB1_WR_OUTPUT_DAGB_*`, `DAGB1_WR_ADDR_DAGB_*`, `DAGB1_WR_DATA_DAGB_*`: per-VC and per-client max-burst and lazy-timer nibble fields.
- `DAGB1_WR_CGTT_CLK_CTRL`, `DAGB1_L1TLB_WR_CGTT_CLK_CTRL`, `DAGB1_ATCVM_WR_CGTT_CLK_CTRL`: write-side clock gating/timing/override controls.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`: write virtual-channel credit and bandwidth limiter fields.
- `DAGB1_WR_*_CREDIT*`: data, misc, OSD, TLB, and atomic FIFO credit controls.
- `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE*` and `DAGB1_WRCLI_*_PENDING`: write-client snoop override and pending state bitmaps.
- `DAGB1_CNTL_MISC`, `DAGB1_CNTL_MISC2`: shared DAGB1 VC remapping, bandwidth timing, clock gating disables, busy masking, HDP CID, and RDRET FIFO deadlock credits.
- `DAGB1_FATAL_ERROR_*`: fatal error filter, clear, and status decoding fields.
- `DAGB1_FIFO_*`, `DAGB1_*_CREDITS_FULL`: FIFO empty/full and credit-full status bitmaps.
- `DAGB1_PERFCOUNTER_*`: performance counter result/configuration/select/trigger fields.
- `DAGB1_L1TLB_REG_RW` and `DAGB1_RESERVE1` through `DAGB1_RESERVE4`: L1 TLB register access controls and reserved full-register masks.
- `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, followed by `DAGB2_RD_*` control, GMI, DAGB, clock, VC, credit, and pending registers.
- `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, plus the beginning of `DAGB2_WR_CNTL`, `DAGB2_WR_GMI_CNTL`, `DAGB2_WR_ADDR_DAGB`, and `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`.

## Control Flow

There is no runtime control flow in this chunk. The comments act as grouping markers for generated register definitions, not code branches.

Compile-time dependency flow is simple:

1. A C translation unit includes this header, usually alongside AMDGPU register offset headers.
2. Register accessor code selects a register offset from a companion header.
3. It uses these `__SHIFT` and `_MASK` constants to compose, extract, or update fields in 32-bit register values.

Because the macros are independent constants, this chunk does not enforce any ordering at compile time. Semantic ordering comes from hardware register programming sequences outside this file.

## State and Hardware Semantics

The chunk names hardware state rather than owning software state. The state can be grouped by function:

- Client routing and arbitration: `RDCLI*`/`WRCLI*` fields define virtual channel selection, TLB-credit participation, urgency thresholds, max/min bandwidth controls, OSD limiter enablement, and maximum outstanding depth. The repeated client layout uses `VIRT_CHAN` bits 0-2, `CHECK_TLB_CREDIT` bit 3, urgency nibbles at bits 4-11, bandwidth fields at bits 12-24/25, and `MAX_OSD` in the upper bits.
- Virtual-channel credits: `*_VC*_CNTL` registers expose storage credit, EA credit, max/min bandwidth enable/value, OSD limiter enable, and max OSD fields. Read and write VC control layouts are similar but not identical to client layouts.
- Pooled credits: `*_CNTL_MISC`, `*_TLB_CREDIT`, `*_RDRET_CREDIT_CNTL*`, `*_WR_DATA_CREDIT`, `*_WR_MISC_CREDIT`, `*_WR_OSD_CREDIT_CNTL*`, and `*_WR_ATOMIC_FIFO_CREDIT_CNTL1` define credit allocation among storage, EA, IO, GMI, pool, TLBs, read-return FIFO, OSD, data burst classes, and atomic FIFO paths.
- DAGB behavior: `*_ADDR_DAGB` and `*_DATA_DAGB` fields cover DAGB enable bits, jump-ahead behavior, self-initialization disable, and hardware identity fields. Output/address/data max-burst and lazy-timer registers divide a 32-bit value into eight 4-bit lanes, either by VC number or client number.
- Clock/power gating: `*_CGTT_CLK_CTRL`, `L1TLB_*_CGTT_CLK_CTRL`, `ATCVM_*_CGTT_CLK_CTRL`, and `DAGB1_CNTL_MISC2` expose on-delay/off-hysteresis, soft-stall override, light-sleep override controls, and individual clock-gating disable bits.
- Pending and occupancy status: `*_PENDING`, `FIFO_EMPTY`, `FIFO_FULL`, and `*_CREDITS_FULL` macros decode full-register or bitmap status fields.
- Error state: `DAGB1_FATAL_ERROR_STATUS0` through `STATUS3` decode valid bit, CID, address low/high, tag, VF/VFID, address space, IO, size, FED, operation, snoop, invalidation, NACK, read-only, memory log, and EOP state. `DAGB1_FATAL_ERROR_CLEAR` provides a single clear bit and `DAGB1_FATAL_ERROR_CNTL` provides a filter number field.
- Performance state: `DAGB1_PERFCOUNTER_LO/HI`, `DAGB1_PERFCOUNTER0_CFG` through `2_CFG`, and `DAGB1_PERFCOUNTER_RSLT_CNTL` define counter value, compare value, perf selection range, mode, enable, clear, start/stop triggers, enable-any, clear-all, and stop-on-saturate controls.
- L1 TLB register access: `DAGB1_L1TLB_REG_RW` defines write/read control bits, VMID exception interrupt control, write-data parity check, read-return check disable, and a wide reserved mask.

## Dependencies

Direct dependencies are implicit:

- The include guard and license are outside this chunk at the top of the file.
- Register address macros are not in this `*_sh_mask.h` file. Consumers must pair these field definitions with the corresponding MMHUB 1.7 offset/register headers.
- Register access helpers such as AMDGPU's `RREG32`, `WREG32`, `REG_SET_FIELD`, or generated field macros are external to this chunk. This header supplies only the raw bit positions and masks that those helpers use.
- Hardware behavior is defined by the MMHUB/DAGB block specification. The header does not state reset values, legal value ranges beyond mask width, side effects, write-one-to-clear behavior, or sequencing constraints.

The chunk is patterned after adjacent DAGB blocks. `DAGB1` definitions continue from earlier lines, while `DAGB2` begins at line 3601 with `// addressBlock: mmhub_dagb_dagbdec2`. The repeated layouts make cross-block consistency important: mismatches between DAGB0/DAGB1/DAGB2 definitions may indicate hardware generation differences or generator defects, but that cannot be proven from this chunk alone.

## Risks

- Boundary incompleteness: line 2366 begins after the `DAGB1_RD_VC1_CNTL` comment and after most of that register's shift fields. Any per-register summary for `DAGB1_RD_VC1_CNTL` must be merged with the previous chunk.
- Boundary incompleteness: line 4719 ends before `DAGB2_WR_OUTPUT_DAGB_MAX_BURST__VC6_MASK` and `__VC7_MASK`, which appear immediately after the requested range. Consumers of this chunk report should not treat `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` as fully covered here.
- Macro-only type safety: values are untyped preprocessor constants. Call sites can combine the wrong register offset with a valid mask macro and still compile.
- Suffix and width assumptions: masks use `L` suffixes and are intended for 32-bit register fields. On platforms where `long` is wider than 32 bits, callers still need to preserve 32-bit register semantics.
- Full-width masks: several pending, snoop override, reserve, and counter fields use `0xFFFFFFFFL`; read-modify-write code must avoid accidentally overwriting status, reserved, or write-sensitive bits when these masks are used.
- Hardware side effects: fields named `CLEAR`, `ENABLE`, `DISABLE_*`, `LS_OVERRIDE*`, `FATAL_ERROR_CLEAR`, and `PERFCOUNTER*_CFG__CLEAR` likely have side effects when written. This header does not encode those side effects.
- Generated repetition risk: many register families repeat the same layout across 16 clients, 8 VCs, and multiple DAGB instances. A single generator or copy/paste error could affect many macros while remaining visually hard to spot.
- Reserved fields: `DAGB1_RESERVE*` and `DAGB1_L1TLB_REG_RW__RESERVE_MASK` expose reserved masks. External writers should not infer that reserved bits are safe to modify merely because a mask is defined.

## Unresolved Cross-Chunk References

- The start of `DAGB1_RD_VC1_CNTL` is outside this range. Lines before 2366 define its comment and the `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, and `OSD_LIMITER_ENABLE` shift fields.
- `DAGB1_RD_VC0_CNTL` is fully outside this range but shares the same VC control pattern as `DAGB1_RD_VC1_CNTL` through `DAGB1_RD_VC7_CNTL`.
- The complete `mmhub_dagb_dagbdec1` address block begins before this chunk. Earlier DAGB1 read-client and read-DAGB address/lazy-timer definitions are needed to describe the whole DAGB1 block.
- The `mmhub_dagb_dagbdec2` block continues after line 4719. The rest of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, subsequent `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER`, write clock controls, write address/data DAGB timers, write VC controls, write credits, status/error/perf/reserve fields, and any later DAGB blocks are outside this chunk.
- Companion register offset definitions are not present in this source file chunk, so no absolute MMIO addresses can be resolved here.
- Actual AMDGPU call sites that read or write these macros are outside this file. This report cannot determine which fields are programmed during init, reset, power management, error handling, or performance counter setup.

## Summary

This chunk is a generated field-definition segment for MMHUB 1.7 DAGB register programming. It supplies the bit-level API for DAGB1 read/write controls, DAGB1 status/error/performance fields, and the beginning of DAGB2 read/write controls. Its main integration value is precise mapping of hardware register fields to shift/mask constants; its main risks are boundary-split registers, lack of type/semantic safety, and side-effect-sensitive hardware fields that require correct use by external register access code.


### chunk_6275adb9a6a3_0003 lines 4720-7079

# Chunk Research: chunk_6275adb9a6a3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 4720-7079

## Scope

This chunk is a generated AMDGPU MMHUB 1.7 register shift/mask header fragment. It contains preprocessor `#define` constants only: no functions, no types, no executable statements, and no runtime storage. The constants describe bit positions and masks for DAGB2 write-side registers and a large part of the DAGB3 read/write register block.

The range starts in the tail of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, before the `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` comment, and ends inside `DAGB3_FATAL_ERROR_STATUS3` before all of that register's masks are visible. There are 2,182 `#define` entries in the requested range.

## APIs and Data Definitions

- Tail of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` at lines 4720-4721: only the final `VC6` and `VC7` masks are included; the shifts and earlier masks are outside this chunk.
- DAGB2 write DAGB output, clock, address, and data controls:
  - `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` defines 4-bit lazy timer fields for `VC0` through `VC7`.
  - `DAGB2_WR_CGTT_CLK_CTRL`, `DAGB2_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB2_ATCVM_WR_CGTT_CLK_CTRL` expose clock gating delay/hysteresis fields plus soft-stall and light-sleep override bits.
  - `DAGB2_WR_ADDR_DAGB*` and `DAGB2_WR_DATA_DAGB*` expose DAGB enable, jump-ahead/self-init identity fields, and per-client `MAX_BURST`/`LAZY_TIMER` nibbles for clients 0-15.
- DAGB2 write virtual-channel and arbitration controls:
  - `DAGB2_WR_VC0_CNTL` through `DAGB2_WR_VC7_CNTL` define per-VC GMI/client level, credit, hysteresis, fair-latency, and enable bits.
  - `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, `DAGB2_WR_MISC_CREDIT`, `DAGB2_WR_OSD_CREDIT_CNTL*`, and `DAGB2_WR_ATOMIC_FIFO_CREDIT_CNTL1` define arbitration, FIFO, TLB, OSD, and atomic-credit fields.
  - `DAGB2_WRCLI_*_PENDING` and snoop override registers define full-width or near-full-width busy/enable bitmaps for write-client pending state and GPU snoop behavior.
- DAGB2 diagnostic and performance registers:
  - `DAGB2_DAGB_DLY`, `DAGB2_CNTL_MISC`, and `DAGB2_CNTL_MISC2` expose delay selection, EA VC remapping, bandwidth gap/init cycles, urgency controls, clock-gating disable bits, HDP CID, and deadlock-credit tuning.
  - `DAGB2_FATAL_ERROR_*` defines fatal error filter/clear/status fields for captured CID, address, tag, VFID/VF, access space, IO/size, FED, operation, snoop, invalidation, NACK, read-only, memlog, and EOP metadata.
  - `DAGB2_FIFO_EMPTY`, `DAGB2_FIFO_FULL`, `DAGB2_WR_CREDITS_FULL`, `DAGB2_RD_CREDITS_FULL`, and `DAGB2_PERFCOUNTER*` define status bitmaps and three configurable performance counters.
  - `DAGB2_L1TLB_REG_RW` and `DAGB2_RESERVE1` through `DAGB2_RESERVE4` expose low-level register read/write and reserved fields.
- DAGB3 address block begins at line 5388 with `// addressBlock: mmhub_dagb_dagbdec3`.
  - `DAGB3_RDCLI0` through `DAGB3_RDCLI15` and `DAGB3_WRCLI0` through `DAGB3_WRCLI15` define per-client request labels and routing attributes such as client ID, VCE/UTCL2 return mapping, virtual-channel use, security, atomic behavior, and pass-through selection.
  - `DAGB3_RD_*` mirrors DAGB read-side control: read DAGB enable/jump fields, output lazy/max-burst VC nibbles, clock-gating controls, per-client address burst/timer fields, VC0-VC7 control, read TLB credit, return-credit controls, and read-client pending bitmaps.
  - `DAGB3_WR_*` mirrors the DAGB2 write-side groups for write control, GMI control, address/data DAGB control, per-client burst/timer fields, VC0-VC7 control, write credits, OSD/atomic controls, snoop override, pending bitmaps, delay, misc, and fatal error capture.

These macros are the local API exposed by this header: consumers combine each `*_SHIFT` and `*_MASK` with the corresponding register offset macro from an offset header to compose, decode, or test hardware register values.

## Control Flow

- Runtime control flow is absent. The only sequencing is the generated declaration order of register groups.
- The logical flow moves from the tail of DAGB2 write-output maximum-burst definitions into complete DAGB2 write-path controls, then diagnostics/perf/status, then into DAGB3's `mmhub_dagb_dagbdec3` block.
- Within each register group, shifts are generally emitted before masks. Consumers are expected to use the matching pair for the same register and field name.
- DAGB3 read definitions precede DAGB3 write definitions, and both use repeated structures: 16 client registers, top-level control registers, per-VC controls, credit/pending controls, and diagnostic/status registers.

## State and Invariants

- All state represented here is hardware state, not C memory state. The header only provides constants that describe register layouts.
- Common invariant patterns visible in the chunk:
  - Eight-VC nibble registers use shifts `0x0, 0x4, ... 0x1c` and masks from `0x0000000F` through `0xF0000000`.
  - Client burst/timer split registers cover clients 0-7 in suffix `0` and clients 8-15 in suffix `1`, again as 4-bit fields.
  - Clock-gating control registers use `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits with the same layout across DAGB2/DAGB3 and read/write/L1TLB/ATCVM variants.
  - VC control groups repeat per virtual channel and expose level/credit/hysteresis/fair-latency/enable fields with consistent masks.
  - Pending and snoop override registers use a full 32-bit `ENABLE` or `BUSY` field, implying bitmap-style interpretation by client index or internal pipeline source.
  - Fatal error status registers are multiword: status0 carries validity/CID/address-low, status1 carries address-high, status2 carries tag/VFID/access attributes, and status3 carries operation/protocol attributes.
- The `L` suffix on mask constants makes them C long integer constants. Consumers must account for the target C type width when shifting or combining these masks.

## Dependencies

- This file depends on inclusion by AMDGPU/MMHUB code that knows the matching register offsets. For this exact ASIC generation, visible paired offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`; for example `regDAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` is defined there at offset `0x0142`, and `regDAGB3_FATAL_ERROR_STATUS3` at offset `0x01f0`.
- Consumers typically also depend on AMDGPU register access helpers and field-preparation macros elsewhere in the driver tree. This chunk itself does not define those helpers.
- The register names and fields are hardware-contract dependencies. Neighboring generated headers for other MMHUB/IP revisions contain similar but not identical layouts, so code must include the header matching the active ASIC version.
- The line range has no include guards or preprocessor conditionals visible; those are outside this chunk and control safe inclusion of the full header.

## Risks

- Because this is a generated hardware interface, a wrong bit mask or shift can silently corrupt hardware programming, status decoding, or diagnostics while still compiling cleanly.
- The chunk starts mid-register at `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, so a reviewer using only this report cannot validate the complete VC0-VC7 layout for that register.
- The chunk ends mid-register at `DAGB3_FATAL_ERROR_STATUS3`; `MEMLOG_MASK` and `EOP_MASK` are immediately after the requested range and are needed for the complete status3 definition.
- DAGB2 and DAGB3 names are highly repetitive. Copy/paste or generated-table drift can produce plausible but wrong references, especially between read/write, address/data, and DAGB2/DAGB3 variants.
- Full-width masks such as `0xFFFFFFFFL` can be sensitive to signedness and width if consumed outside the established kernel register helper patterns.
- Cross-generation reuse is risky: nearby `mmhub_1_8_0_sh_mask.h` changes some fatal error status3 fields, so assuming all MMHUB revisions share this exact bit layout would be unsafe.

## Unresolved Cross-Chunk References

- The beginning of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` is before line 4720.
- The remaining masks for `DAGB3_FATAL_ERROR_STATUS3` and following DAGB3 FIFO/performance-counter definitions are after line 7079.
- The include guard, file-level license/provenance, and any generated-file comments are outside this chunk.
- Register offset definitions live outside this chunk in the corresponding `mmhub_1_7_offset.h` file.
- Actual read/modify/write call sites that use these macros are outside this header and must be inspected separately to determine which fields are actively programmed by the Linux AMDGPU driver.


### chunk_dde6b5611f88_0004 lines 7080-9439

# Chunk Research: chunk_dde6b5611f88_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 7080-9439

## Scope Summary

This chunk is part of a generated AMD MMHUB 1.7 shift/mask header. It contains preprocessor constants only: no functions, types, local variables, branches, or executable statements. The macros define bit-field shifts and masks for DAGB register blocks used by the AMDGPU MMHUB driver when composing or decoding MMIO register values.

The range starts in the tail of `DAGB3_FATAL_ERROR_STATUS3`, then finishes late `DAGB3` diagnostic/performance/L1TLB helper registers. It fully covers the `addressBlock: mmhub_dagb_dagbdec4` block, exposed with `DAGB4_*` macro prefixes. It then starts `addressBlock: mmhub_dagb_dagbdec5` and covers early `DAGB5_*` read-side definitions through the first field of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`.

Within the requested lines there are 2,185 `#define` entries: 1,092 `__SHIFT` constants and 1,093 `_MASK` constants. The one-mask excess is caused by chunk boundaries: line 7080 begins with remaining masks from a prior register, while line 9439 ends after only the first shift of the next register.

## APIs And Data Surface

The exported API is a generated set of C preprocessor names with the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code includes this header together with `mmhub_1_7_offset.h`: the offset header supplies `regDAGB*` register addresses, and this chunk supplies field packing and extraction constants for those addresses.

Major macro groups visible in this chunk:

- `DAGB3` tail: final fatal-error status masks, FIFO empty/full status, read/write credit-full status, three perf-counter configuration registers, perf-counter low/high/result control registers, L1TLB register read/write controls, and reserve registers.
- Complete `DAGB4` block: 16 read clients, read global controls, read address/output DAGB controls, read virtual-channel controls, read pending and credit/status registers, 16 write clients, write global/address/data/output DAGB controls, write virtual-channel controls, write pending and credit/status registers, snoop override controls, delay/misc control registers, fatal-error controls/status, FIFO/credit status, perf counters, L1TLB register access, and reserve registers.
- Partial `DAGB5` block: 16 read clients, read global/GMI/address/output DAGB controls, read clock-gating controls, L1TLB and ATCVM read clock-gating controls, and `DAGB5_RD_ADDR_DAGB_MAX_BURST0`.

Common field schemas repeat across clients and virtual channels. `RDCLI*` and `WRCLI*` entries expose virtual-channel selection, TLB-credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD fields. Read/write VC controls expose max bandwidth, max burst, lazy timer, and limiter fields. Clock-gating registers expose delay/hysteresis plus soft-stall and light-sleep override bits. Pending/status registers generally provide a single wide `BUSY`, `EMPTY`, `FULL`, or `RESERVE` field.

## Control Flow And Programming Model

There is no direct C control flow in this chunk. The implied control flow is the standard register-programming path:

1. `mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` and `mmhub/mmhub_1_7_sh_mask.h`.
2. Runtime MMHUB code selects a register address from the companion offset header, such as `regDAGB4_RDCLI0`.
3. Callers pack field values by shifting with the matching `__SHIFT` constant and constraining or clearing bits with the matching `_MASK`.
4. Readback paths decode status, pending, credit, fatal-error, and perf-counter values with the same masks and shifts.

The generated order is hardware-register order, not an algorithmic order. For each register comment, shifts normally appear first and masks follow. The complete `DAGB4` block mirrors earlier and later DAGB instances, which allows higher-level code or generated tables to treat DAGB instances as repeated hardware units while using instance-specific macro prefixes.

## State Represented

The macros describe hardware state in MMHUB DAGB data path arbitration and diagnostics:

- Client arbitration and QoS state: per-read-client and per-write-client virtual channel, urgency, bandwidth, OSD, and TLB-credit settings for clients 0-15.
- Read/write DAGB behavior: enable bits, jump-ahead/self-init controls, `WHOAMI`, jump mode, per-output and per-client max-burst/lazy-timer fields, and write data DAGB routing/credits.
- Virtual-channel behavior: per-VC max bandwidth, burst, lazy timer, limiter, and shared/level controls for read and write channels.
- Credit and pending state: TLB, return, data, misc, OSD, atomic FIFO, ask/go/global-send/TLB/OARB/OSD/DBUS pending bits, FIFO empty/full flags, and read/write credit-full flags.
- Clock/power gating state: CGTT clock controls for read/write, L1TLB read/write, and ATCVM read/write paths, including on delay, off hysteresis, soft-stall override, and light-sleep override fields.
- Error and diagnostic state: fatal-error control/clear/status registers with address, client ID, tag, VF/VFID, operation, TMZ, snoop, invalidate, NACK, read-only, memory-log, and EOP fields; perf-counter value/config/result-control registers.
- L1TLB register-access state: write/read control, VMID exception interrupt control, write-data parity checking, read-return checking disable, and reserved bits.

The header does not encode whether a field is read-only, write-only, write-one-clear, or read/write. That access behavior must come from hardware documentation or from the MMHUB driver paths that consume these macros.

## Dependencies

Direct compile-time dependency is preprocessor-level: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this file and the matching `mmhub_1_7_offset.h`. The offset header contains corresponding `regDAGB3_*`, `regDAGB4_*`, and `regDAGB5_*` address macros plus base-index definitions. These shift/mask definitions are only meaningful when paired with those register offsets and the register access helpers in AMDGPU.

The chunk also depends on generated naming consistency across the whole ASIC register set. Consumers and table macros can synthesize or reference names by token, so `DAGB4_RDCLI0__VIRT_CHAN__SHIFT` must match the spelling of both the register token and the field token used elsewhere. No local include guards or helper macros are defined in this line range; this is a slice of a larger generated header.

Cross-version generated headers such as other `mmhub_*_sh_mask.h` files show the same DAGB schemas with different instance counts or ASIC-specific field layouts. That makes this file part of a family of hardware-generation contracts rather than standalone logic.

## Risks And Invariants

The main risk is bit-position correctness. A wrong shift or mask can silently program the wrong hardware field, affecting MMHUB arbitration, virtual-channel routing, clock gating, TLB behavior, credit accounting, or error handling. Because these constants are usually used in low-level MMIO writes, such mistakes can present as hangs, memory faults, performance regressions, missed diagnostics, or unreliable recovery.

Important invariants visible in this chunk:

- Most fields have exactly one `__SHIFT` and one `_MASK` definition with matching register and field names.
- Multi-client and multi-VC registers use repeated 4-bit lanes at shifts `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, and `0x1c`.
- `RDCLI*` and `WRCLI*` client registers are structurally identical for clients 0-15 within `DAGB4`, and `DAGB5_RDCLI*` follows the same read-client schema.
- Pending/status registers commonly expose a full-width `0xFFFFFFFFL` mask, while FIFO and credit status registers use narrower masks.
- `DAGB4` has both read and write halves plus diagnostics; `DAGB5` is incomplete in this chunk and cannot be treated as a complete DAGB instance here.

Callers must still mask input values before shifting if helper code does not do so centrally. Register names containing `CLEAR`, `STATUS`, `OVERRIDE`, or `RESERVE` also require care: read-modify-write flows can accidentally acknowledge status, force debug behavior, or alter reserved bits if access semantics are not respected.

## Unresolved Cross-Chunk References

- Lines before 7080 contain the start of `DAGB3_FATAL_ERROR_STATUS3`, including the shifts and earlier masks for the same status register. This chunk only begins at the `MEMLOG` and `EOP` masks.
- Earlier chunks contain the rest of the `DAGB3` block, including its read/write client, DAGB control, fatal-error, and other register definitions not visible here.
- The next chunk continues `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`; line 9439 includes only `CLIENT0__SHIFT`, so the remaining shifts/masks for that register and the rest of `DAGB5` are unresolved here.
- Companion register address definitions live in `mmhub_1_7_offset.h`, not in this chunk. Without those offsets, these field constants do not identify actual MMIO addresses.
- Runtime semantics for enumerated fields such as virtual channel, urgency, bandwidth window, GMI level, jump mode, soft-stall override, fatal-error operation, and perf-counter selection are not defined in this header. They must be resolved from AMD MMHUB documentation or the `mmhub_v1_7.c` code paths that program/read these registers.


### chunk_8246b6399aad_0005 lines 9440-11794

# Chunk Research: chunk_8246b6399aad_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 9440-11794

## Scope

This chunk is a middle slice of the generated AMD MMHUB 1.7 shift/mask header. It contains C preprocessor constants only: `#define` entries for register field shift positions and masks. There are no functions, structs, enums, typedefs, inline helpers, conditionals, or executable statements in the requested range.

The visible range covers the end of the `DAGB5` block and the start of the `mmhub_ea_mmeadec0` address block. The chunk begins inside the `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0` field list, continues through read/write DAGB5 client, virtual-channel, credit, pending, error, FIFO, and performance-counter fields, then switches at line 10749 to `MMEA0` memory/EA decoder fields for DRAM and GMI request grouping, prioritization, and address normalization. The final line is only the comment for `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`; that register's field macros begin in the next chunk.

Within lines 9440-11794, there are 2,181 visible `#define` lines across 171 register-name groups. The visible macro split is 1,090 `__SHIFT` definitions and 1,091 `_MASK` definitions; the one-extra mask is caused by the chunk starting after an omitted `CLIENT0__SHIFT` from the previous line range. Prefix counts are 1,205 `DAGB5_*` macros and 976 `MMEA0_*` macros.

## APIs And Data Defined

The API surface is the generated macro namespace consumed by AMDGPU register access code and register-table initializers. Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, with values written as long integer constants such as `0x0000000FL`.

Major visible `DAGB5` register families:

- Read DAGB address controls and timing: tail of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`, `DAGB5_RD_ADDR_DAGB_MAX_BURST1`, and `DAGB5_RD_ADDR_DAGB_LAZY_TIMER1`.
- Read virtual-channel controls: `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL`, each exposing storage/EA credits, max/min bandwidth enable/value fields, OSD limiter enable, and max OSD.
- Read side miscellaneous and credit state: `DAGB5_RD_CNTL_MISC`, `DAGB5_RD_TLB_CREDIT`, `DAGB5_RD_RDRET_CREDIT_CNTL`, `DAGB5_RD_RDRET_CREDIT_CNTL2`, plus busy/pending bitmaps for ask/go/global-send/TLB/OARB/OSD.
- Write clients: `DAGB5_WRCLI0` through `DAGB5_WRCLI15`, each mapping virtual channel, TLB-credit checking, high/low urgency, bandwidth limits, OSD limiter, and max OSD fields.
- Write DAGB and output controls: `DAGB5_WR_CNTL`, `DAGB5_WR_GMI_CNTL`, `DAGB5_WR_ADDR_DAGB`, `DAGB5_WR_OUTPUT_DAGB_MAX_BURST`, `DAGB5_WR_OUTPUT_DAGB_LAZY_TIMER`, and write-side clock-gating controls for `DAGB5_WR`, `DAGB5_L1TLB_WR`, and `DAGB5_ATCVM_WR`.
- Write address/data DAGB client timing: max-burst and lazy-timer groups for clients 0-15 on address and data paths, plus `DAGB5_WR_DATA_DAGB`.
- Write virtual-channel controls: `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL`, mirroring the read VC field shape.
- Write-side credit and pending state: TLB, data, miscellaneous, OSD, atomic FIFO, snoop override/value, and pending bitmaps including DBUS ask/go.
- Diagnostics and global status: `DAGB5_DAGB_DLY`, `DAGB5_CNTL_MISC`, `DAGB5_CNTL_MISC2`, fatal-error control/clear/status registers, FIFO empty/full, write/read credit full masks, three performance counter configuration registers, result control, `DAGB5_L1TLB_REG_RW`, and four reserve registers.

Major visible `MMEA0` register families:

- DRAM and GMI client-to-group maps: `*_CLI2GRP_MAP0` maps CIDs 0-15 and `*_CLI2GRP_MAP1` maps CIDs 16-31 using 2-bit group fields. Separate read and write maps exist for DRAM and GMI.
- DRAM and GMI group-to-virtual-channel maps: `*_GRP2VC_MAP` maps groups 0-3 to 3-bit VC values, again split by read/write and DRAM/GMI.
- Request accumulation and laziness: `*_LAZY` registers provide per-group delay plus request accumulation threshold, timeout, and idle maximum fields.
- CAM and page burst controls: `*_CAM_CNTL` defines depth, reorder limit, refill-chain, and page-based chaining fields; page-burst registers define read/write low/high burst limits.
- Priority calculation controls: age, queuing, fixed, urgency, urgency masking, and quantitative priority threshold registers for DRAM and GMI read/write paths.
- Address normalization: base/limit/offset registers for normal ranges 0-3 and mega ranges 0-1 define validity, legacy MMIO hole enable, interleave channel/die/socket/address selection, base/limit address, destination fabric ID, and high-address offset fields.
- Address-normalization hole controls: DRAM and GMI hole control registers define hole validity and offset.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time constants that are expanded by consumers using token-pasting and bitfield update helpers.

The implied consuming flow is:

1. A driver source includes this `*_sh_mask.h` file together with the matching MMHUB offset header.
2. Register access code selects a register name and field name.
3. Helper macros combine `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to clear, pack, extract, or update the field in a 32-bit MMIO register value.
4. Hardware state changes only when external code writes the resulting value to MMIO.

Because these constants describe hardware bit layouts, an incorrect shift or mask can redirect a field update to a different field without causing a compiler error. The chunk therefore affects control flow indirectly through hardware configuration results: bandwidth scheduling, virtual channel routing, credit accounting, error reporting, address normalization, and memory fabric routing can change if consumers use wrong values.

## State And Data Effects

The chunk itself has no mutable state. It defines symbolic compile-time data for hardware register fields.

External state affected by consumers includes:

- DAGB5 read/write scheduling: max burst, lazy timers, virtual channel routing, bandwidth windows, OSD limits, urgency levels, and GMI/DAGB jump controls.
- DAGB5 credit and pending state: credit counters/limits and busy masks for TLB, OARB, OSD, global-send, data bus, and related request paths.
- Clock and low-power behavior: clock-gating timing and override bits for write, L1 TLB write, and ATCVM write blocks.
- Diagnostics and fault state: fatal error filtering/clear/status fields, FIFO/credit-full status bits, and performance counter select/mode/trigger/control fields.
- MMEA0 request arbitration and routing: CID-to-group, group-to-VC, lazy accumulation, CAM depth/reorder, priority coefficients, urgency masking, and quantitative thresholds.
- MMEA0 address decoding/normalization: range validity, interleave configuration, fabric destination, base/limit/offset selection, mega-range setup, and DRAM/GMI hole offsets.

The regular field shapes are state invariants in their own right. For example, client maps pack 16 2-bit CIDs into one 32-bit register, max-burst/lazy client tables commonly pack eight 4-bit clients into one register, and urgency masks map CIDs 0-31 to one bit each.

## Dependencies

- The paired offset header for the same IP version supplies register addresses; this file supplies only bit positions and masks.
- AMDGPU/MMHUB C code and generated register tables depend on the exact macro names and the `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK` spelling convention.
- Bitfield helper macros elsewhere in the driver are expected to combine these values for pack/extract/update operations. This chunk does not define those helpers.
- Hardware semantics are external to this header. Names identify likely behavior, but valid value ranges, reset values, programming order, and side effects must be taken from the ASIC register specification or consuming driver code.
- Adjacent chunks define omitted portions of the same generated header and are required for whole-file validation of balanced shift/mask pairs.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Hand edits to numeric constants are high risk because a syntactically valid mask/shift can still program the wrong hardware field.
- Shift/mask pairs must match field widths. Many patterns are mechanically regular, such as 4-bit fields at shifts `0x0, 0x4, ... 0x1c`, 2-bit CID group fields, 3-bit group/priority fields, and 32-bit busy or mask bitmaps.
- Token-pasting consumers require exact macro spelling. Renaming a register prefix, field token, or suffix can break compilation even when the value remains correct.
- Repeated register shapes are intentional. `DAGB5_WRCLI0` through `DAGB5_WRCLI15`, `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL`, and many DRAM/GMI read/write priority registers share field layouts by design.
- Some full-register masks such as busy, reserve, and performance-counter low fields use `0xFFFFFFFFL`; static checks should not flag them as overbroad without register context.
- The range begins and ends mid-structure. Local validation would see an apparent extra mask at the beginning and an incomplete comment-only register at the end; those are chunking artifacts, not necessarily source defects.
- Address normalization fields are especially sensitive because base, limit, interleave, hole, and destination-fabric values can affect memory routing. A wrong mask here may compile cleanly while causing broad memory access failures.

## Unresolved Cross-Chunk References

- Lines before 9440 contain the start of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`, including the missing `CLIENT0__SHIFT` and its register comment.
- Lines after 11794 contain the fields for `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG` and subsequent address-decoder registers; line 11794 alone does not define that register's API.
- The matching MMHUB 1.7 offset header is needed to map these field definitions to MMIO addresses.
- Consuming AMDGPU code is needed to determine which fields are actively programmed, read-only status, write-one-to-clear, reserved, or debug-only.
- Reset values, legal programming sequences, and hardware-specific constraints are not visible in this generated mask header chunk.


### chunk_b5654aec7503_0006 lines 11795-14149

# Chunk Research: chunk_b5654aec7503_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 11795-14149

## Scope

This chunk is a generated AMD MMHUB 1.7 register field mask/shift header segment. It contains C preprocessor definitions only: no functions, structs, enums, runtime branches, or executable statements. The visible API is the set of `#define` symbols that describe bit positions and bit masks for MMHUB EA/MMEA address-decode, arbitration, priority, performance-counter, EDC, DSM, clock-gating, error-status, and MMEA1 DRAM/GMI request-group registers.

The range contains 2,176 `#define` lines: 1,089 `__SHIFT` macros and 1,087 `_MASK` macros. The mismatch is caused by chunk boundaries: the first four lines are the tail of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, and the final two lines are the beginning of `MMEA1_GMI_WR_CLI2GRP_MAP0`.

## APIs And Register Families

The macro namespace exported by this chunk is the API. Driver code can include this header and use symbols of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` when composing or decoding 32-bit register values. These definitions are paired with register-offset declarations in companion headers, most likely the corresponding `*_offset.h` file for MMHUB 1.7.

The chunk starts with the tail of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, defining `LOG2_ADDR64K_SPACE0/1` fields, then defines the complete `MMEA0_ADDRNORMGMI_NP2_CHANNEL_CFG` fields for spaces 2 and 3. `MMEA0_ADDRDEC_BANK_CFG` and `MMEA0_ADDRDEC_MISC_CFG` describe DRAM/GMI bank masks, bank-group selection/interleaving, VCM enables, PCH/channel/chip-select/rank-mask fields, and related DRAM-versus-GMI variants.

The `MMEA0_ADDRDECDRAM_HARVEST_ENABLE` and `MMEA0_ADDRDECGMI_HARVEST_ENABLE` blocks define force-enable and forced-value bits for address bits B3 through B5. The following repeated `MMEA0_ADDRDEC0`, `MMEA0_ADDRDEC1`, and `MMEA0_ADDRDEC2` register families describe three address decoder instances. For each instance, the chunk includes base address fields for `CS0..CS3` and `SECCS0..SECCS3`, address masks for chip-select pairs, address geometry fields such as `NUM_BANK_GROUPS`, `NUM_RM`, row/column counts, `HI_COL_EN`, address selector fields for banks/rows/channels, column selector fields, and rank-map selectors with row-MSB inversion controls.

Near lines 12592-12605, the chunk includes empty/comment-only markers for `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, then field definitions for `MMEA0_ADDRNORM_MEGACONTROL_ADDR0/1` and DRAM/GMI address-high masking. These fields encode normalized address sizing/masking rather than arbitration policy.

The `MMEA0_IO_*` block defines IO client-to-group mapping and IO arbitration controls. `MMEA0_IO_RD_CLI2GRP_MAP0/1` and `MMEA0_IO_WR_CLI2GRP_MAP0/1` map client IDs 0-31 into 2-bit groups. Read/write combine-flush registers expose group timers and combine mode. IO priority registers define group aging rates, age/queue/fixed/urgency coefficients, urgency modes, per-client urgency masks for CIDs 0-31, and three quantized priority-threshold registers for read and write paths.

The `MMEA0_SDP_*` block defines final arbitration and credit policy across DRAM, GMI, and IO traffic. It includes DRAM/GMI SDP arbitration burst limits and early-switch controls, final burst limits and throttles, per-group priorities for DRAM/GMI/IO read and write groups, SDP tag/write/read response credits, tag reserves for VC0-VC7, VCC/VCD reserve pools, request pass/chain/block controls, and broader `MMEA0_MISC` policy bits for relative priority, early write return, link-manager behavior, and chip-select switching/favoring.

The performance, error-detection, diagnostics, and clock-control area includes `MMEA0_LATENCY_SAMPLING`, `MMEA0_PERFCOUNTER_LO/HI`, `MMEA0_PERFCOUNTER0_CFG`, `MMEA0_PERFCOUNTER1_CFG`, and `MMEA0_PERFCOUNTER_RSLT_CNTL`. The EDC/DSM blocks define counters for SEC/DED/SED events in DRAM, GMI, IO, read-return, write-return, command/data/page memories, plus control fields for SRAM initialization, single-shot and continuous test modes, error injection enables, delayed injection selection, injection delay, EDC mode, error status/interrupt behavior, clock-gating/stall/soft override fields, address-decoder channel selection, and always-on link-manager part-ack settings.

At line 13695 the chunk enters `addressBlock: mmhub_ea_mmeadec1`. The MMEA1 portion mirrors a subset of arbitration definitions for DRAM and GMI. It includes MMEA1 DRAM read/write client-to-group maps for CIDs 0-31, DRAM group-to-VC maps, lazy timer/threshold controls, CAM controls, page-burst mode, aging/queuing/fixed/urgency coefficients, priority quantization thresholds, and GMI read client-to-group maps for CIDs 0-31. The final two lines begin `MMEA1_GMI_WR_CLI2GRP_MAP0` but do not include the complete register definition.

## Control Flow

There is no runtime control flow. The declarative pattern is:

1. A comment names a register or address block.
2. One or more `__SHIFT` macros assign bit positions for fields in that register.
3. Matching `_MASK` macros define the bit masks used with those shifts.
4. Repeated hardware instances reuse the same layout under different prefixes, such as `MMEA0_ADDRDEC0/1/2`, read/write IO priority blocks, DRAM/GMI SDP priority blocks, and MMEA1 read/write priority blocks.

The closest thing to flow is the hardware-configuration sequence implied by consumers: select a register offset from a companion offset header, use these masks/shifts to update specific fields, and write the resulting value through AMDGPU MMIO/register helpers. This chunk does not contain the helpers or the ordering requirements.

## State

The chunk has no mutable C state. It encodes compile-time constants that describe mutable hardware state held in MMHUB registers. Important state represented by the bitfields includes:

- Address normalization and decode state for DRAM and GMI, including channel sizing, bank masks, bank group layout, chip-select base/mask pairs, row/column/bank/rank mapping, secondary chip selects, and harvest overrides.
- Client grouping and scheduling state for IO, DRAM, and GMI request paths, including 2-bit group IDs for CIDs, group-to-VC selection, priority aging, queuing, fixed priority, urgency mode, and quantization thresholds.
- SDP arbitration and credit state, including burst limits, read-only VC flags, error halt/event behavior, response credits, tag reserves, VCC/VCD reserves, request block levels, and chain overrides.
- Observability state for latency sampling and two performance counters, including selector ranges, modes, start/stop triggers, clear bits, and saturation behavior.
- Reliability and diagnostic state, including EDC counters/modes, DSM SRAM init/test/error-injection controls, error status and interrupt behavior, clock-gating overrides, and AON link-manager part-ack controls.

Because these symbols are global preprocessor names, incorrect values affect every translation unit that includes this header and can silently target the wrong hardware bit.

## Dependencies

This chunk depends on surrounding generated-header conventions:

- The include guard, generated-file metadata, and the beginning of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG` are outside the requested line range.
- Companion MMHUB register offset headers provide register addresses. This `*_sh_mask.h` file only defines field positions and masks.
- AMDGPU register-update helpers or generated macros are expected to combine values with `FIELD << __SHIFT` and `_MASK`; no such helpers are defined here.
- Hardware semantic details such as reset values, access permissions, write-one-to-clear behavior, and sequencing rules are not represented in this chunk.
- The `MMEA1` address block starts in this range but continues into the next chunk, so consumers need later definitions for complete GMI write mapping and subsequent MMEA1 registers.

## Risks And Edge Cases

- The chunk starts mid-register at `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`; the register comment and any prior fields are outside this range.
- The chunk ends after only two `MMEA1_GMI_WR_CLI2GRP_MAP0` shift definitions. The masks and remaining CID fields must be taken from the next chunk.
- Several comment-only register markers have no visible fields in this range, including `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, `MMEA0_DSM_CNTLB`, and `MMEA0_DSM_CNTL2B`. These may be intentionally empty generated registers, reserved placeholders, or definitions split elsewhere.
- Many fields intentionally use dense full-word layouts, such as CID masks for 32 clients and 8-bit threshold/quota packs. Off-by-one shifts or using a mask from the read variant with a write register may compile cleanly but modify the wrong bits.
- DRAM and GMI fields often have parallel names with different prefixes. Manual edits or generated-database drift could cross-wire DRAM/GMI settings without C type checking.
- Some macros have names ending in `_MASK_MASK`, such as `MMEA0_IO_RD_PRI_URGENCY_MASKING__CID0_MASK_MASK`. This is generated naming, not a typo: the field is named `CID0_MASK`, and the macro suffix adds `_MASK`.
- Fields using high bits such as `0x80000000L`, `0xE0000000L`, or `0xFFFFFFFFL` rely on consumers treating register values as unsigned-width bit patterns. Signed promotion mistakes in handwritten code can produce subtle bugs.
- Error-status, EDC, DSM, and clock-gating fields can have side effects on real hardware, but this header does not identify which bits are read-only, sticky, clear-on-write, or write-one-to-clear.

## Unresolved Cross-Chunk References

- Previous chunk: beginning of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, the containing `addressBlock` metadata for `MMEA0`, and any file-level guard/generation comments.
- Next chunk: completion of `MMEA1_GMI_WR_CLI2GRP_MAP0` and the rest of the `mmhub_ea_mmeadec1` address block.
- Offset definitions for all registers named here, likely in the matching MMHUB 1.7 offset header.
- Call sites that program these fields, especially address decoder setup, memory-harvest programming, MMHUB arbitration tuning, EDC/DSM diagnostics, clock-gating control, and interrupt/error handling.
- Hardware documentation or generated register database entries for reset values, access attributes, legal field values, and ordering constraints.


### chunk_f9d392392143_0007 lines 14150-16503

# Chunk Research: chunk_f9d392392143_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`  
Line range: 14150-16503

## Scope

This chunk is part of AMDGPU's generated MMHUB 1.7 register bitfield header. It contains preprocessor constants for `MMEA1_*` register fields: each hardware register field is exposed as a `__SHIFT` macro and a matching `_MASK` macro. The chunk starts mid-register in `MMEA1_GMI_WR_CLI2GRP_MAP0` and continues through GMI arbitration, address normalization/decoding, IO arbitration, SDP arbitration/credits, miscellaneous MMEA1 controls, latency/performance counters, EDC counters, and DSM/error-injection controls, ending at `MMEA1_DSM_CNTL2`.

There are no C functions, structs, enums, or runtime statements in this range. The public API surface is entirely macro names and integer constants used by MMHUB programming code to compose or decode 32-bit register values.

## APIs Exposed

The visible macros cover these major register families:

- GMI request grouping and arbitration: `MMEA1_GMI_WR_CLI2GRP_MAP0/1`, `MMEA1_GMI_RD/WR_GRP2VC_MAP`, `MMEA1_GMI_RD/WR_LAZY`, `MMEA1_GMI_RD/WR_CAM_CNTL`, `MMEA1_GMI_PAGE_BURST`, `MMEA1_GMI_RD/WR_PRI_*`, and GMI urgency masking.
- Address normalization and address decode: `MMEA1_ADDRNORM_*`, `MMEA1_ADDRNORMDRAM/GMI_*`, `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, `MMEA1_ADDRDECDRAM/GMI_HARVEST_ENABLE`, and repeated `MMEA1_ADDRDEC0/1/2_*` chip-select, row/column/bank, rank-multiplier, and secondary-chip-select selectors.
- IO arbitration and grouping: `MMEA1_IO_RD/WR_CLI2GRP_MAP0/1`, combine flush controls, group burst limits, priority aging/queuing/fixed/urgency controls, urgency masks, and quantum priority thresholds.
- SDP controls: `MMEA1_SDP_ARB_DRAM`, `MMEA1_SDP_ARB_GMI`, `MMEA1_SDP_ARB_FINAL`, DRAM/GMI/IO priority maps, tag and virtual-channel credit reserves, and `MMEA1_SDP_REQ_CNTL`.
- Diagnostics and counters: `MMEA1_MISC`, `MMEA1_LATENCY_SAMPLING`, `MMEA1_PERFCOUNTER_LO/HI`, `MMEA1_PERFCOUNTER0/1_CFG`, `MMEA1_PERFCOUNTER_RSLT_CNTL`, `MMEA1_EDC_CNT`, and `MMEA1_EDC_CNT2`.
- DSM/error injection: `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, an empty `MMEA1_DSM_CNTLB` marker, and `MMEA1_DSM_CNTL2`.

Common API patterns:

- Per-field shifts use names like `MMEA1_SDP_ARB_FINAL__GMI_BURST_LIMIT__SHIFT`.
- Per-field masks use names like `MMEA1_SDP_ARB_FINAL__GMI_BURST_LIMIT_MASK`.
- Packed repeated fields are laid out at regular bit intervals, for example 2-bit client group fields for client IDs, 3-bit virtual-channel/group priority fields, 4-bit priority fields, 6-bit credit fields, 8-bit thresholds, and full 32-bit one-bit-per-client urgency masks.

## Control Flow

There is no executable control flow in this chunk. At compile time, the C preprocessor makes these constants available to files including `mmhub_1_7_sh_mask.h`. Runtime behavior is controlled by external code that combines these masks and shifts with register read/modify/write helpers.

The implicit data flow is:

1. A consumer selects a `regMMEA1_*` offset from the paired `mmhub_1_7_offset.h` header.
2. It composes a field value with the corresponding `MMEA1_*__FIELD__SHIFT` and `MMEA1_*__FIELD_MASK` macros.
3. It writes the resulting 32-bit value to MMHUB hardware, or reads a register and extracts fields with the same constants.

## State

This chunk defines no storage and mutates no software state. The state represented by the macros is MMHUB hardware register state:

- GMI and IO client-to-group maps assign request client IDs to arbitration groups.
- Group-to-VC, priority, aging, queuing, urgency, lazy accumulation, CAM, burst, and quantum fields influence request scheduling and fairness.
- Address normalization/decode fields describe address ranges, interleave settings, hole offsets, channel/chip-select/rank/bank/row/column selection, harvest forcing, and DRAM/GMI split behavior.
- SDP fields control final arbitration, read-only virtual-channel marking, throttling, error behavior, request chaining/pass-PW overrides, and credit reservation.
- Counter and diagnostic fields select latency samplers, performance events, result control, EDC count fields, DSM irritator data, single-write enables, error injection enables, and injection delay.

The values are all compile-time constants with `L`-suffixed masks, generally intended for 32-bit register words.

## Dependencies

This header is guarded by `_mmhub_1_7_SH_MASK_HEADER` outside this range and is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c`. The chunk depends on surrounding generated register headers and AMDGPU register-access conventions:

- `mmhub_1_7_offset.h` provides the matching `regMMEA1_*` register offsets and base index macros.
- Driver code typically uses AMDGPU register helpers and field macros outside this header to apply these `SHIFT` and `MASK` values.
- Adjacent chunks in this same file define earlier and later MMHUB bitfields, including the beginning of the register block that is already in progress at line 14150.

No Linux kernel APIs are called directly in this chunk.

## Risks

- The chunk begins inside `MMEA1_GMI_WR_CLI2GRP_MAP0`; `CID0_GROUP` and `CID1_GROUP` shifts are outside this range, while their masks are visible. A merged report must recover the complete register definition from the previous chunk.
- The line `//MMEA1_DSM_CNTLB` has no visible field macros before `MMEA1_DSM_CNTL2`; this may be an intentionally empty generated marker or fields may be defined in an adjacent/generated companion block. Consumers should not assume usable `MMEA1_DSM_CNTLB__*` macros from this range.
- These constants must match hardware documentation and the paired offset/default headers exactly. A wrong shift or mask would silently program the wrong bits in MMHUB registers.
- Many registers have nearly identical DRAM/GMI, RD/WR, IO/GMI, and ADDRDEC0/1/2 patterns. Copy/paste or script-generation errors are hard to detect visually because names differ by small tokens while masks remain similar.
- Several fields occupy high bits, including masks such as `0x80000000L` and `0xFC000000L`; signedness assumptions in consumers can matter if values are stored in signed types.
- Address decode and normalization fields control memory routing and interleave behavior. Misprogramming these fields can cause incorrect memory addressing, routing to the wrong fabric ID, or broken harvested-part configurations.
- Diagnostic and DSM fields expose error counting/injection controls. Accidental writes to injection enable or DSM single-write fields could alter reliability-test behavior or trigger fault paths.

## Unresolved Cross-Chunk References

- The complete `MMEA1_GMI_WR_CLI2GRP_MAP0` definition starts before line 14150.
- The matching register offsets and base indices are in `mmhub_1_7_offset.h`, not in this chunk.
- Register defaults, reset values, and hardware semantic descriptions are not present in this `sh_mask` header.
- The consumer code that decides when and how to program these fields is outside the line range, primarily in MMHUB driver implementation files such as `mmhub_v1_7.c`.
- Any later `MMEA1_DSM_CNTL2A`, `MMEA1_DSM_CNTL2B`, or subsequent DSM-related field definitions are outside this chunk.


### chunk_423f730f8688_0008 lines 16504-18864

# Chunk Research: chunk_423f730f8688_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 16504-18864

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 1.7 shift/mask register header. It contains register field metadata only: comments and `#define` constants, with no functions, structs, enums, includes, executable statements, or include-guard boundaries visible in this range.

The range defines 2,174 macros: 1,102 `__SHIFT` constants and 1,072 `_MASK` constants. The imbalance is because the chunk ends mid-register in `MMEA2_IO_WR_PRI_URGENCY_MASKING`, after all 32 shift constants and only the first two mask constants. The standard API pattern is `REGISTER__FIELD__SHIFT` for a low bit position and `REGISTER__FIELD_MASK` for the corresponding bit mask.

## APIs And Data Defined

The first part completes late `MMEA1` memory-management engine arbiter fields:

- `MMEA1_DSM_CNTL2A` error injection fields for DRAM read/write page memory, IO read/write command/data memory, and GMI read/write page memory.
- `MMEA1_CGTT_CLK_CTRL` clock-gating timing and override fields, including on delay, off hysteresis, spare fields, low-power state override, and soft/stall overrides for write/read/return/register paths.
- `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_EDC_CNT3` fields for error-detection behavior, fatal/error status reporting, interrupt controls, and DED count fields for page/command memory blocks.
- `MMEA1_MISC2`, `MMEA1_ADDRDEC_SELECT`, and `MMEA1_MISC_AON` fields for arbitration swap/priority controls, request blocking state, address-decoder channel selection, and always-on link-manager acknowledgement timing.

Most of the chunk is the `mmhub_ea_mmeadec2` address block for `MMEA2`. It defines field layouts for the second MMEA address decoder and its DRAM, GMI, and IO routing/priority controls:

- DRAM and GMI client-to-group maps: `MMEA2_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA2_DRAM_WR_CLI2GRP_MAP0/1`, `MMEA2_GMI_RD_CLI2GRP_MAP0/1`, and `MMEA2_GMI_WR_CLI2GRP_MAP0/1`. Each maps 32 client IDs into 2-bit group values across two 32-bit registers.
- DRAM and GMI group-to-virtual-channel maps, lazy thresholds, CAM controls, page-burst sizes, aging coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, quantized priority thresholds, and GMI urgency masking per CID.
- Address normalization registers: base, limit, offset, mega-base, mega-limit, mega-control, DRAM/GMI hole controls, non-power-of-two channel configuration, and masking controls.
- Address decoder configuration: bank/misc config, DRAM/GMI harvest enables, and three repeated decoder instances `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`.
- Per-decoder chip-select fields for base addresses, address masks, address configs, address selectors, column selectors, and row/memory selectors for CS01, CS23, SECCS01, and SECCS23.
- IO-side client maps, read/write combine-flush controls, group burst controls, priority aging, queuing, fixed priority, urgency, and per-CID urgency masking.

The repeated macro families are part of the exported API. Consumers may rely on exact names such as `MMEA2_ADDRDEC1_COL_SEL_LO_CS23__COL2__SHIFT` or token-pasted forms produced by register helper macros, so suffixes like `RD` vs `WR`, `DRAM` vs `GMI` vs `IO`, and decoder instance numbers are semantically significant.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or access memory. Its constants influence control flow only indirectly when compiled into MMHUB programming and diagnostics code.

Typical consuming flow is:

1. A MMHUB implementation includes `mmhub_1_7_offset.h` for register addresses and `mmhub_1_7_sh_mask.h` for field definitions.
2. Register helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent mask/shift helpers token-paste a register and field name into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Driver code reads, writes, decodes, or reports hardware MMIO register state using the paired offset and field metadata.

The visible chunk primarily describes hardware state used by memory fabric routing, arbitration, priority scheduling, address normalization, address decoding, and RAS/error reporting. Those behaviors are implemented by hardware and by driver users outside this header.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its state impact is contractual: it describes how 32-bit MMHUB register values are packed.

The hardware state represented by these definitions includes:

- Error injection and error reporting state for `MMEA1_DSM_CNTL2A`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_EDC_CNT3`.
- Clock gating and power-management override state in `MMEA1_CGTT_CLK_CTRL`.
- Request routing and QoS state for MMEA2 DRAM/GMI/IO clients, including 2-bit CID-to-group fields, group-to-VC mapping, lazy scheduling thresholds, CAM counters, burst limits, aging, queuing, fixed priority, urgency, and quantized priority thresholds.
- Address normalization and decode state that maps incoming addresses onto channels, chip selects, banks, rows, columns, masks, and harvested resources.
- Request blocking, address-decoder selection, hole handling, non-power-of-two channel handling, and per-CID urgency masking.

Incorrect values in this header would not corrupt local process memory, but they can make downstream code program or decode the wrong hardware bits. For this chunk, that could affect memory routing, request priority, address decoding, RAS accounting, or fatal-error interrupt behavior.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes both `mmhub/mmhub_1_7_offset.h` and `mmhub/mmhub_1_7_sh_mask.h`. In the visible consumer search, it uses token-pasted field macros through `SOC15_REG_FIELD`, especially for MMEA EDC and status reporting tables.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h` supplies the matching `regMMEA*` register-address and base-index constants. This chunk only supplies bit positions and masks.
- SOC15 register helper macros from the AMDGPU common code are required to turn these field definitions into read/write or decode expressions. The helper contract depends on exact macro spelling.
- Default-value headers for nearby MMHUB generations show corresponding reset/default constants for many of these register names, but defaults are not defined in this chunk.
- Sibling MMHUB shift/mask headers, such as `mmhub_9_1_sh_mask.h`, `mmhub_9_4_1_sh_mask.h`, and `mmhub_1_8_0` era files, contain similar MMEA register families. Those similarities are useful for comparison only; the MMHUB 1.7 field map must remain hardware-specific.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit error in a shift or mask can silently set, clear, or decode an adjacent hardware field.
- Macro names are API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Pairing with the offset header is mandatory. These macros do not identify absolute MMIO addresses, and using them with a register address from another ASIC generation can produce valid C that programs the wrong hardware contract.
- Repeated blocks must stay aligned across instances. `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` use nearly identical base/mask/config/select/column/row selector layouts; copy/paste or generation drift could compile cleanly while changing only one decoder instance.
- CID maps and urgency masks are dense 32-client layouts. Missing or shifted `CIDn` entries would alter per-client routing or priority behavior for all higher client IDs.
- Some register comments have no visible field macros in this slice, for example `MMEA1_DSM_CNTL2B`; this likely means the register has no generated field definitions here or is represented elsewhere. Consumers must not infer a full register layout from a comment alone.
- The file is generated hardware contract data. Manual edits should be treated as high risk unless regenerated from the authoritative register database or checked against hardware documentation.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding `MMEA1_DSM_CNTL2` and `MMEA1_DSM_CNTL*` definitions. This chunk starts exactly at the `MMEA1_DSM_CNTL2A` heading, but its semantic family begins earlier with related DSM controls.
- `MMEA1_DSM_CNTL2B` is visible only as a comment at line 16533, with no field definitions in this chunk. Whether it is intentionally empty, reserved, or defined elsewhere requires adjacent generated data or hardware documentation.
- The chunk begins the `mmhub_ea_mmeadec2` address block at line 16641. Other MMEA address blocks and equivalent `MMEA0`, `MMEA1`, `MMEA3`, or later `MMEA2` control/status definitions are outside this range.
- The chunk ends inside `MMEA2_IO_WR_PRI_URGENCY_MASKING`. Lines after 18864 complete the remaining mask constants for `CID2` through `CID31`, then continue into IO quantized priority threshold registers.
- The matching register addresses, base indices, reset defaults, and all runtime programming paths are outside this chunk.


### chunk_973fec957f3d_0009 lines 18865-21217

# Chunk Research: chunk_973fec957f3d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 18865-21217

## Scope

This chunk is a generated AMD MMHUB 1.7 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values, grouped by `//REGISTER_NAME` comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements in this range.

The range starts inside the mask half of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, after that register's comment and shift definitions. It then finishes the `MMEA2` control/status region and enters `// addressBlock: mmhub_ea_mmeadec3`, covering much of the `MMEA3` arbitration and address-normalization/decoder layout. The range ends after the complete `MMEA3_ADDRDEC2_BASE_ADDR_SECCS1` field pair; `MMEA3_ADDRDEC2_BASE_ADDR_SECCS2` starts in the following line outside this chunk.

## APIs and Register Surfaces

The API exposed here is the generated macro namespace consumed by AMDGPU MMHUB code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line range contains 2,176 `#define` directives: 1,073 visible shift macros and 1,103 visible mask macros. The imbalance is expected because the chunk begins inside `MMEA2_IO_WR_PRI_URGENCY_MASKING` masks.

Major register surfaces visible in this chunk:

- `MMEA2` IO priority and SDP arbitration: tail of IO write priority urgency masking for client IDs 2-31; IO read/write priority quantum thresholds for groups 0-3; SDP DRAM/GMI/final arbitration burst limits, early read/write switching, bank-state decoupling, read-only VC flags, error-event/halt-request controls, GMI stretch, and DRAM/GMI throttle bits.
- `MMEA2` priority, credits, reserves, and request policy: SDP DRAM/GMI/IO read/write group priority nibbles, tag limits, read/write response credits, tag reserve values for VC0-VC7, VCC/VCD reserve credit pools, distribute-pool bits, request pass/write/atomic overrides, chain overrides, inner domain mode, and read/write/atomic block levels.
- `MMEA2` miscellaneous control and monitoring: relative priority selectors, early write return enables for VC0-VC7, early SDP original data, link-manager dynamic/halt/reconnect/idle thresholds, chip-select preference/switch controls, latency sampler selectors, performance counter low/high/config/result-control fields, clock-gating timing/override controls, EDC mode, error status, request blocking, address-decoder channel selection, and always-on link-manager part-ack controls.
- `MMEA2` EDC and DSM fields: correctable/double/fatal-style count fields for DRAM, GMI, IO, return-tag, page, and MAM memories across `EDC_CNT`, `EDC_CNT2`, and `EDC_CNT3`; diagnostic/single-write irritator fields in `DSM_CNTL` and `DSM_CNTLA`; error-injection and injection-delay controls in `DSM_CNTL2` and `DSM_CNTL2A`. `MMEA2_DSM_CNTLB` and `MMEA2_DSM_CNTL2B` appear as comments with no field macros in this slice.
- `MMEA3` DRAM and GMI arbitration: client-ID-to-group maps for CID0-CID31, group-to-VC maps, lazy request accumulation delays/thresholds/timeouts/idle maximums, CAM depth/reorder/refill-chain controls, page burst limits, priority aging coefficients/rates, queuing and fixed priority thresholds, urgency thresholds/offsets, urgency masking for all CID bits on GMI read/write, and priority quantum threshold registers.
- `MMEA3` address normalization: base/limit registers for address ranges 0-3, offset registers for ranges 1 and 3, megabase/megalimit ranges 0-1, legacy MMIO hole enablement, interleave channel/die/socket/address selectors, destination fabric IDs, high address offsets, DRAM/GMI hole controls, and non-power-of-two channel configuration.
- `MMEA3` address decoder setup: bank masks and bank-group selection/interleave for DRAM and GMI, miscellaneous VCM/PCH/channel/chip-select/RM masks, DRAM/GMI harvest force-enable/value bits, decoder instance 0 and 1 base/mask/config/address-select/column-select/RM-select fields, and the beginning of decoder instance 2 base-address chip-select fields through `SECCS1`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering:

1. Register comments name a hardware register.
2. One or more `__SHIFT` macros describe field bit positions.
3. Matching `_MASK` macros describe field bit masks.
4. Address-block comments, such as `mmhub_ea_mmeadec3`, mark register-database regions.

The implicit consuming flow is external: AMDGPU code includes this header with the matching offset header, uses token-pasting helper macros such as `SOC15_REG_FIELD(...)` or direct field names, shifts/masks values, then performs MMIO read/write or read-modify-write operations against the hardware register offsets. This file does not itself validate values or enforce register access semantics.

## State Model

This chunk models hardware register bit layout, not software-owned state.

- Arbitration state includes client-to-group membership, group-to-VC routing, burst limits, aging rates, urgency thresholds, fixed-priority thresholds, lazy accumulation policy, CAM depth and reorder limits, and per-client urgency masks.
- Request/credit state includes SDP tag and response credit limits, per-VC reserves, distribute-pool bits, request block levels, pass-through/chain override flags, and request-blocked status bits.
- Error and diagnostic state includes EDC counters, error status flags, fatal interrupt controls, data parity flags, FUE/FED behavior, DSM irritator data, single-write enables, error-injection enables, select-inject-delay controls, and global injection delay fields.
- Monitoring state includes latency sampler route/type/VC fields and performance counter selectors, trigger values, enable/clear bits, saturation stop, and counter result fields.
- Address state includes normalized base/limit/offset windows, fabric destination IDs, legacy MMIO holes, DRAM/GMI hole offsets, interleave geometry, NP2 channel size fields, bank and rank-mask selectors, harvest forcing bits, chip-select enable/base/mask fields, column bit selectors, row mapping, bank mapping, channel bit selectors, and RM/invert-row-MSB selectors.

## Dependencies

Direct dependencies are preprocessor-level only:

- Consumers need the companion generated MMHUB offset/register headers to pair these field masks with register addresses such as `mmMMEA2_EDC_CNT` or `mmMMEA3_*`.
- AMDGPU helper macros such as `SOC15_REG_FIELD`, register-entry tables, and MMIO helpers depend on exact macro spelling. The field macros here are often accessed through token pasting rather than direct textual references.
- In-tree consumers visible by search include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which uses `MMEA2_EDC_CNT`, `MMEA2_EDC_CNT2`, `MMEA2_EDC_CNT3`, and related fields for MMHUB RAS/error reporting tables, and `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which references MMEA2/MMEA3 RAS status registers adjacent to this namespace.
- Runtime meaning depends on the MMHUB 1.7 hardware register database and the AMDGPU code that knows whether each register is read-only status, write-one-to-clear, write-triggered command, or safe for read-modify-write.

## Risks and Edge Cases

- The first visible lines are masks for `MMEA2_IO_WR_PRI_URGENCY_MASKING__CID2_MASK_MASK` through `CID31`; the register comment, shifts, and `CID0`/`CID1` masks are in the previous chunk. Chunk-local validators must not flag these as standalone orphan masks.
- Several field names naturally include `MASK`, producing macro names such as `*_CID2_MASK_MASK` and `*_ADDR_MASK_MASK`. This is generated from hardware field names and should not be normalized.
- `MMEA2_DSM_CNTLB` and `MMEA2_DSM_CNTL2B` comments appear without local field macros. They may represent empty/reserved generated register entries rather than a missing parse.
- EDC, DSM, error-status, clear-status, request-blocking, clock-gating override, and address-decoder fields can materially affect hardware behavior when written. A mask being defined here does not imply the field is safe to write without the register access contract.
- Address normalization/decoder fields use many repeated CS/SECCS, CS01/CS23, decoder-instance, column, row, bank, RM, and channel-bit patterns. Manual edits are high risk because off-by-one errors can silently corrupt address routing.
- Many fields are packed at non-byte widths, for example 2-bit CID group fields, 3-bit VC and aging fields, 5-bit channel masks, and high address fields beginning at bit 12. Consumers must mask before shifting and preserve unrelated bits on read-modify-write paths.
- This file is generated. Hand changes to names or values can break token-paste consumers even if nearby numeric patterns look obvious.

## Unresolved Cross-Chunk References

- `MMEA2_IO_WR_PRI_URGENCY_MASKING` begins before line 18865. Its register comment, all shift definitions, and the `CID0`/`CID1` mask definitions are in the previous chunk.
- Earlier `MMEA2` arbitration and address-block context, including the matching `MMEA2_IO_RD_PRI_URGENCY_MASKING` block, is outside this line range.
- `mmhub_ea_mmeadec3` continues after line 21217 with `MMEA3_ADDRDEC2_BASE_ADDR_SECCS2`, `SECCS3`, decoder 2 masks/config/selectors, and likely further MMEA3 decoder/register surfaces.
- Register offsets, base indices, reset values, and defaults are not present in this `*_sh_mask.h` chunk. They must be resolved from companion generated MMHUB headers.
- Runtime control sequences for MMHUB arbitration tuning, RAS/EDC collection, DSM injection, request blocking, clock gating, and address-decoder programming live in AMDGPU source files and cannot be proven from this macro-only slice alone.


### chunk_241a67dd82fa_0010 lines 21218-23554

# Chunk Research: chunk_241a67dd82fa_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 21218-23554

## Scope

This chunk is a generated C preprocessor register-field header fragment for AMD MMHUB 1.7. It contains only `#define` constants for field shifts and masks; there are no functions, types, executable statements, branches, includes, or inline helpers in this line range.

The fragment defines 2,184 macros: 1,095 `__SHIFT` constants and 1,089 `_MASK` constants. All definitions belong to `MMEA3_` or `MMEA4_` register namespaces:

- `MMEA3_`: 1,228 macros, completing a large part of the `mmhub_ea_mmeadec3` register block.
- `MMEA4_`: 956 macros, beginning the `mmhub_ea_mmeadec4` register block at line 22533.

## API Surface

The API exposed by this chunk is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for the field.

Downstream C code typically combines these constants with register read/write helpers and field-prep idioms. This chunk does not define the register addresses themselves; it only provides field metadata for registers whose address macros are expected in a companion offset/header file.

Major `MMEA3_` register groups visible here:

- `MMEA3_ADDRDEC2_*`: secondary chip-select base addresses, address masks, address configuration, bank/row/column selectors, row-map selectors, and address-normalization controls.
- `MMEA3_IO_*`: IO read/write client-to-group maps, group burst limits, combine/flush timers, aging/fixed/queue/urgency priority coefficients, urgency masking, and quantum priority thresholds.
- `MMEA3_SDP_*`: SDP arbitration for DRAM/GMI/final output, per-target priorities, tag/response credits, VC tag and credit reservations, and request-control override/blocking fields.
- `MMEA3_MISC*`, `MMEA3_MISC_AON`, `MMEA3_CGTT_CLK_CTRL`: global arbitration behavior, early write-return enables, link-manager timing, request blocking, clock-gating/test controls, and always-on link-manager behavior.
- `MMEA3_LATENCY_SAMPLING`, `MMEA3_PERFCOUNTER*`: sampler source/type/VC fields and performance counter configuration/result-control fields.
- `MMEA3_EDC_*`, `MMEA3_DSM_*`, `MMEA3_ERR_STATUS`: EDC counters/mode, DSM/error-injection controls, and error status/interrupt/busy bits.

Major `MMEA4_` register groups visible here:

- `MMEA4_DRAM_*`: DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation controls, CAM depth/reorder controls, page-burst limits, and priority coefficients/thresholds.
- `MMEA4_GMI_*`: GMI equivalents of the DRAM arbitration/control families, including page-based chaining bits in GMI CAM controls and urgency masking for CIDs 0-31.
- `MMEA4_ADDRNORM_*`: address-normalization base/limit/offset and megabase/megalimit fields for ranges 0 through part of 1.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is structural and generated:

1. The chunk resumes inside an `MMEA3_ADDRDEC2_BASE_ADDR_SECCS*` family, starting at `SECCS2`.
2. It continues through `MMEA3_ADDRDEC2`, IO arbitration/priority, SDP arbitration, performance, EDC/DSM, error, and miscellaneous controls.
3. At line 22533, the comment `// addressBlock: mmhub_ea_mmeadec4` begins the `MMEA4_` address block.
4. `MMEA4_` definitions mirror many `MMEA3_` arbitration patterns for DRAM and GMI paths, then enter address-normalization range definitions.
5. The chunk ends inside the `MMEA4_ADDRNORM_MEGABASE_ADDR1` definition family.

Any runtime behavior is imposed by code that includes this header and writes hardware registers using these macros.

## State Model

The macros describe hardware register state, not software-owned state. The visible state categories include:

- Address decode and normalization state: chip-select enable/base bits, address masks, bank/row/column bit selectors, interleave parameters, destination fabric IDs, base/limit addresses, and high-address offsets.
- Request classification state: client ID to arbitration group maps for DRAM/GMI/IO read and write paths; group to VC maps for DRAM/GMI.
- Arbitration and QoS state: burst limits, lazy request accumulation thresholds/timeouts, CAM depths, reorder limits, fixed/aging/queuing/urgency coefficients, urgency modes, urgency masks, and quantum thresholds.
- SDP transaction state: priorities across DRAM/GMI/IO, tag limits, read/write response credits, VC reserves, request pass/chain/block-level overrides, read-only VC flags, and error-trigger controls.
- Reliability/debug state: EDC counters, EDC mode, DSM irritator data, error injection enables/delays, error status, fatal interrupt controls, and clock/test overrides.
- Observability state: latency sampler selectors and performance counter selection, trigger, enable, clear, saturation, and compare fields.

Most field layouts use compact repeated packing: 2-bit CID group entries, 3-bit priority/VC/coefficient fields, 4-bit selectors or priorities, 6/7/8-bit thresholds/credits, 12-bit-aligned base/limit addresses, and single-bit feature enables.

## Dependencies

This chunk depends on the broader generated register-header ecosystem:

- Include consumers need the companion register offset/address macros for `MMEA3_*` and `MMEA4_*`; this chunk only provides shifts and masks.
- Correct use depends on field-preparation/readback helpers elsewhere in the AMDGPU driver, typically helpers that shift values by `__SHIFT` and mask with `_MASK`.
- Semantic correctness depends on ASIC MMHUB 1.7 hardware documentation or the generator source that produced these constants.
- The definitions are part of a continuous generated file; adjacent chunks are required to see complete register families at both boundaries.

## Risks

- Boundary incompleteness: the chunk starts after `MMEA3_ADDRDEC2_BASE_ADDR_SECCS0/1` and ends before the rest of `MMEA4_ADDRNORM_MEGABASE_ADDR1` siblings, so isolated analysis can miss family-wide consistency.
- Generated macro drift: manual edits to a generated mask header could silently desynchronize masks/shifts from hardware register specs or matching address headers.
- Copy/paste symmetry risk: many DRAM/GMI, read/write, and MMEA3/MMEA4 families are nearly identical. A single field-width or mask typo would be hard to detect by visual inspection.
- Write-side risk: consumers that fail to mask shifted values before register writes can corrupt neighboring fields because many registers densely pack unrelated controls.
- Signedness/width risk: masks use `L` suffixes and include high-bit values such as `0x80000000L` and `0xFFFFFFFFL`; consumers should use unsigned-width-safe operations where possible.
- Hardware behavior risk: fields touching request blocking, fatal interrupts, error injection, EDC bypass/propagation, clock overrides, and arbitration throttles can hang, degrade, or mask errors if programmed incorrectly.

## Unresolved Cross-Chunk References

- Previous chunk: `MMEA3_ADDRDEC2_BASE_ADDR_SECCS0` and `MMEA3_ADDRDEC2_BASE_ADDR_SECCS1` immediately precede line 21218 and are needed to complete the secondary chip-select base-address family.
- Previous chunks likely contain the beginning of the `mmhub_ea_mmeadec3` address block and earlier `MMEA3_ADDRDEC*` definitions.
- Next chunk: `MMEA4_ADDRNORM_MEGABASE_ADDR1` continues after line 23554, followed by `MMEA4_ADDRNORM_MEGALIMIT_ADDR1`; those are required to complete the address-normalization mega range started here.
- Later chunks likely continue additional `MMEA4_ADDRNORM_*`, MMEA4 IO/SDP/perf/EDC/misc families, and possibly subsequent address blocks.
- Register address definitions, inclusion guards, file-level provenance, and any generator metadata are outside this chunk.


### chunk_3679f3feba69_0011 lines 23555-25911

# Chunk Research: chunk_3679f3feba69_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 23555-25911

## Scope

This chunk is a generated-style MMHUB 1.7 shift/mask header slice. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, structs, enums, conditionals, or executable statements.

The range starts in the middle of `MMEA4_ADDRNORM_MEGABASE_ADDR1`, after that register's earlier shift fields, and then covers the tail of the `mmhub_ea_mmeadec4` block: address normalization, address decode channels 0-2, IO arbitration/priority, SDP arbitration, performance/RAS/DSM/clock/error/misc fields, and `MMEA4_MISC_AON`. At line 25479 it switches to `addressBlock: mmhub_ea_mmeadec5`, covering `MMEA5` DRAM client/group mapping and DRAM priority controls, then ends mid-register in `MMEA5_GMI_RD_CLI2GRP_MAP1`.

Within the requested range there are 2,175 visible `#define` lines and 180 visible comment lines. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask.
- Register comments of the form `//MMEA...` group the following shift/mask symbols by hardware register.
- The `L` suffix on masks makes the constants long integer literals, matching the rest of AMD's generated register headers.

## APIs And Data Defined

The public surface is a set of preprocessor symbols for MMHUB MMEA4/MMEA5 register bitfield extraction and composition. These symbols are intended to be used with matching `mmhub_1_7_offset.h` register offset macros and helpers such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or related AMDGPU register access macros.

Major visible `MMEA4` register families include:

- Address normalization and routing fields: `ADDRNORM_MEGALIMIT_ADDR1`, DRAM/GMI hole controls, non-power-of-two channel config, DRAM/GMI global hash controls, megacontrol registers, and DRAM/GMI masking.
- Address decode fields for `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`: base address enables for primary and secondary chip-selects, address masks, address config, bank/row/column selectors, row-mask selectors, channel-bit selection, and row-MSB inversion.
- IO client arbitration fields: read/write client-to-group maps for CIDs 0-31, combine flush, group burst, age/queuing/fixed/urgency coefficients, urgency mode/masking, and quantized priority thresholds.
- SDP arbitration and credit fields: DRAM/GMI/final arbitration burst limits, readonly VC flags, error/halt request controls, priority maps, credits, tag/VCC/VCD reserves, and request control.
- RAS and test-related fields: `PERFCOUNTER_*`, `EDC_CNT`, `EDC_CNT2`, `EDC_CNT3`, `EDC_MODE`, DSM single-write/error-injection controls, `ERR_STATUS`, and `LATENCY_SAMPLING`.
- Clock and misc controls: `CGTT_CLK_CTRL`, `MISC`, `MISC2`, `ADDRDEC_SELECT`, and always-on link-manager partial-ack controls in `MISC_AON`.

Visible `MMEA5` families begin at the `mmhub_ea_mmeadec5` address block and include:

- DRAM read/write client-to-group maps for CIDs 0-31.
- DRAM group-to-VC maps, lazy timer controls, CAM controls, page burst controls, and DRAM read/write priority age, queuing, fixed, urgency, and quantized-priority threshold registers.
- The beginning of GMI read client-to-group maps: all of `MMEA5_GMI_RD_CLI2GRP_MAP0` and the shift half of `MMEA5_GMI_RD_CLI2GRP_MAP1` for CIDs 16-28.

## Control Flow

There is no direct runtime control flow in this chunk. It affects control flow only through code that includes the header and expands these macros at compile time.

Typical consuming flow is:

1. MMHUB 1.7 driver code includes `mmhub_1_7_offset.h` and `mmhub_1_7_sh_mask.h`.
2. Register helper macros paste register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code reads a 32-bit MMIO register, extracts a field with `(value & mask) >> shift`, or constructs a new field value with shift/mask helpers.
4. The resulting value is used to configure hardware address decode/arbitration/RAS behavior or to report hardware status.

In this tree, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header. The visible direct use that maps strongly to this chunk is the RAS table around `MMEA4_EDC_CNT`, `MMEA4_EDC_CNT2`, `MMEA4_EDC_CNT3`, and corresponding MMEA5 EDC registers; the table uses `SOC15_REG_FIELD(...)` to fill masks and shifts, then `mmhub_v1_7_get_ras_error_count()` extracts SEC/DED counts from register values.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes packed hardware state that may be read or written elsewhere.

Hardware state represented by the `MMEA4` part includes:

- Physical address range validity, fabric destination ID, DRAM/GMI hole offsets, base/limit/megabase/megacontrol settings, channel interleave selectors, and address masking/hash controls.
- Address decoder state for DRAM/GMI channel ranges, chip-select enables, base/mask values, bank/bank-group/row/column mapping, row-mask mapping, and harvested bank controls.
- IO scheduling state for client ID grouping, VC mapping, burst size, priority aging, queuing, fixed priority, urgency modes, per-client urgency masks, and quantized priority thresholds.
- SDP scheduling state for DRAM/GMI/IO burst limits, readonly VCs, error/halt behavior, throttling, credits, reserve counts, and request-blocking behavior.
- RAS/diagnostic state for EDC counters, fatal/unrecoverable error propagation, error status/clear/busy/interrupt flags, DSM irritator data, single-write triggers, injected-error enables, and injection delays.
- Clock/power-control state for CGTT on/off timing, light-sleep override, soft stall/override controls, and always-on link manager partial-ack behavior.

Hardware state represented by the `MMEA5` part includes DRAM read/write client grouping, DRAM group-to-VC mapping, lazy behavior, CAM controls, page bursts, and DRAM read/write priority coefficients/thresholds. The GMI read mapping state begins at the end of the range but is incomplete.

Field names containing `STATUS`, `COUNT`, `BUSY`, `REQUESTS_BLOCKED`, `PERFCOUNTER`, `RSLT`, or `LATENCY` are likely status/counter paths by naming convention. Names containing `ENABLE`, `MASK`, `CLEAR`, `BYPASS`, `OVERRIDE`, `SELECT`, `THRESHOLD`, `PRIORITY`, `BURST`, `CREDITS`, or `INJECT` are likely control/configuration paths. This header does not encode access permissions, reset values, side effects, or write-one-to-clear rules.

## Dependencies

- `mmhub_1_7_offset.h` supplies the matching `regMMEA*` register offsets used with these field macros.
- `amdgpu/mmhub_v1_7.c` is the direct include user found in this tree. Its RAS paths depend on the EDC counter masks/shifts in this header to decode correctable and uncorrectable MMHUB error counts.
- AMDGPU/SOC15 helper macros outside this chunk, including `SOC15_REG_ENTRY`, `SOC15_REG_FIELD`, `REG_SET_FIELD`, `RREG32*`, and `WREG32*`, provide the actual register addressing and MMIO access.
- Neighboring chunks in this same oversized header define the missing beginning of `MMEA4_ADDRNORM_MEGABASE_ADDR1`, the rest of `MMEA5_GMI_RD_CLI2GRP_MAP1`, later MMEA5 GMI/IO/SDP/RAS fields, and the header guard/footer.
- The semantic source of truth is likely AMD's generated register database or hardware specification. This header exposes numeric bit layout but not policy-level programming sequences.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any shift or mask error can silently decode the wrong hardware field or write unrelated packed bits.
- The range contains many highly repetitive MMEA4 address decoder groups for channels 0-2 and chip-select pairs. Copy/paste mistakes between `CS01`, `CS23`, `SECCS01`, `SECCS23`, `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` are plausible and would still compile.
- Read/write and DRAM/GMI/IO register families are parallel but not interchangeable. Confusing `RD` with `WR`, `DRAM` with `GMI`, or `IO` with `SDP` would change scheduling or error reporting behavior.
- Error-counter fields are consumed by RAS code. A wrong `EDC_CNT*` mask/shift can over-report, under-report, or misclassify SEC/DED/FED/DED counters.
- DSM and error-injection controls are sensitive diagnostic paths. Setting an enable field or injection delay with stale data could intentionally create hardware errors.
- Error status fields mix status, clear, busy, ignore, and interrupt-control names in one register. Consumers need access-mode documentation before writing these fields.
- Some register comments have no following macros in this chunk, such as `MMEA4_DSM_CNTLB` and `MMEA4_DSM_CNTL2B`, so a parser must not assume every comment introduces visible fields.
- The line range starts and ends mid-register-definition, so local checks for complete shift/mask pairs will produce false positives unless adjacent chunks are considered.
- Generated token spelling is part of the API. Names such as `SED_COUNT`, `DED_COUNT`, `FUE_FLAG`, `FED`, `CSGROUP`, and `CLI2GRP` should not be normalized without checking all macro users.

## Unresolved Cross-Chunk References

- Lines before 23555 contain the comment and earlier fields for `MMEA4_ADDRNORM_MEGABASE_ADDR1`, including `ADDR_RNG_VAL`, `LGCY_MMIO_HOLE_EN`, interleave fields, and possibly the register comment. This chunk only starts at `BASE_ADDR__SHIFT` and masks.
- The earlier MMEA4 address normalization base/limit/offset ranges and previous MMEA instances are outside this chunk, so the full memory-range programming sequence cannot be reconstructed here.
- Lines after 25911 complete `MMEA5_GMI_RD_CLI2GRP_MAP1` with CIDs 29-31 and all mask fields, then likely continue into MMEA5 GMI write, IO, SDP, RAS, DSM, clock, and error-status definitions.
- Absolute register offsets, reset defaults, read/write permissions, write-clear behavior, and sequencing constraints require `mmhub_1_7_offset.h`, default headers if present, driver code, or hardware documentation.
- This chunk shows MMEA4 almost complete and MMEA5 just beginning. Cross-instance equivalence between MMEA4 and MMEA5 cannot be assumed from this slice alone.


### chunk_2e2c7386cb63_0012 lines 25912-28266

# Chunk Research: chunk_2e2c7386cb63_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`  
Line range: 25912-28266

## Scope

This chunk is a generated-style AMD MMHUB 1.7 register shift/mask header segment. It contains only C preprocessor constants for register bit positions and masks; it defines no functions, structs, enums, storage, includes, or executable statements.

The range starts inside `MMEA5_GMI_RD_CLI2GRP_MAP1` with the final `CID29`-`CID31` group shifts and the `CID16`-`CID31` masks. It then covers the rest of the visible MMEA5 GMI scheduling fields, address normalization and address decode fields, IO scheduling fields, SDP arbitration/credit fields, miscellaneous latency and link-manager controls, performance counter controls, EDC counters, and the beginning of DSM error-injection controls. The range ends inside `MMEA5_DSM_CNTL2` after `GMIWR_CMDMEM_ENABLE_ERROR_INJECT__SHIFT`.

## APIs And Macro Surface

The public surface is macro-only. Each visible register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are meant to be paired with matching MMHUB 1.7 register address/offset macros from sibling generated headers, then consumed by AMDGPU register helpers or open-coded MMIO read-modify-write logic. The chunk contributes 2,174 visible `#define` entries.

Major visible macro families include:

- `MMEA5_GMI_*`: GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, page burst control, age/queue/fixed/urgency/urgency-mask arbitration, and priority quantums.
- `MMEA5_ADDRNORM*`: base/limit/offset/megabase/megalimit address range fields, legacy MMIO hole enable, interleave channel/die/socket selection, DRAM/GMI hole controls, non-power-of-two channel configuration, global and masking controls.
- `MMEA5_ADDRDEC*`: bank and miscellaneous address decode controls, DRAM/GMI harvest forcing, per-address-decoder base addresses for chip selects and secondary chip selects, masks, address configuration, address selects, column selects, and row/module selects. The repeated `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` blocks share the same layout.
- `MMEA5_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst, age/queue/fixed/urgency/urgency-mask arbitration, and priority quantums.
- `MMEA5_SDP_*`: SDP DRAM/GMI/final arbitration, DRAM/GMI/IO priority, tag/response credits, VC tag reserve and VCC/VCD reserve pools, and request pass/chain/block overrides.
- `MMEA5_MISC` and `MMEA5_LATENCY_SAMPLING`: relative priority toggles, early write return per VC, link-manager thresholds/delays, midchain/last-CS arbitration preferences, write-to-read switching policy, and two latency sampler selectors.
- `MMEA5_PERFCOUNTER*`: low/high counter result field placement, two performance counter configuration registers, and performance result control for selecting, triggering, enabling, clearing, and saturating counters.
- `MMEA5_EDC_CNT*` and `MMEA5_DSM_CNTL*`: SEC/DED/SED error count fields across DRAM, GMI, IO, return-tag, and MAM memories, plus DSM irritator and error-injection control fields.

## Control Flow

There is no runtime control flow in this chunk. The implied programming flows are encoded by the register groupings and field names:

- Traffic scheduling setup can map GMI/IO clients to four groups, map groups to virtual channels, tune lazy accumulation thresholds/timeouts, set CAM depth/reorder limits, and configure age/fixed/urgency/quantum arbitration for read and write traffic.
- Address setup can enable address ranges, set base/limit addresses, choose interleave geometry, apply high-address offsets, configure DRAM/GMI holes, and program repeated address decoder instances for chip-select, secondary chip-select, column, row/module, bank, and harvest behavior.
- SDP setup can configure burst limits, early read/write switching, read-only VC behavior, throttling, response/tag credit limits, per-VC reserve pools, and request override/blocking modes.
- Debug and telemetry paths can select latency samplers, configure performance counters, read low/high counter result fields, and inspect EDC counters.
- Error-injection/debug flows are implied by DSM single-write, irritator-data, and error-inject enable/delay selectors, but the header does not say which fields are safe outside validation or manufacturing contexts.

All actual sequencing, polling, locking, reset ordering, and register writes must be implemented by consumers elsewhere in the driver.

## State Represented

The constants describe hardware-visible MMHUB state rather than C state:

- Client classification state: 2-bit per-client group assignments for GMI and IO clients, split across map0/map1 registers for client IDs 0-15 and 16-31.
- Virtual-channel and arbitration state: group-to-VC selection, group delay, request accumulation thresholds, page/group burst, queue enable/disable, fixed priority, age, urgency, urgency masking by priority/client/VC, and priority quantum values.
- Address normalization state: valid address ranges, base/limit addresses, destination fabric IDs, interleave channel/die/socket fields, address-select fields, legacy MMIO hole enable, high-address offset enable/value, and DRAM/GMI hole/NP2/global/masking controls.
- Address decode state: bank masks, bank group selection/interleave, channel/PCH/CS/RM masks, harvest force bits, per-decoder base/mask/config/select/column/row-module mapping for primary and secondary chip selects.
- SDP resource state: burst and throttle controls, read-only VCs, error/halt behavior, tag limit, write/read response credits, per-VC tag reserve, VCC/VCD credit reserve, pool distribution, chain/pass/block request controls, and inner domain mode.
- Observability state: latency sampler source/direction/VC selectors, performance counter select/range/mode/enable/clear fields, result select/start/stop triggers, clear-all, enable-any, and stop-on-saturate controls.
- Reliability and injection state: EDC SEC/DED/SED count fields for command/page/data/tag memories and DSM controls for injecting or irritating selected DRAM, GMI, IO, return-tag, and MAM memories.

## Dependencies

This chunk depends on the broader generated AMD register header ecosystem:

- Matching MMHUB 1.7 offset/address definitions are required to turn these field masks into concrete register accesses.
- AMDGPU code must use the same macro naming convention when composing and extracting fields, typically via register helper macros that shift values into masks or read values back out.
- Correctness depends on the hardware register specification and the generator that emitted both this `*_sh_mask.h` file and the corresponding address headers.
- The repeated block structure depends on adjacent chunks for complete register families: this chunk starts after the beginning of `MMEA5_GMI_RD_CLI2GRP_MAP1` and ends before the rest of `MMEA5_DSM_CNTL2`.

No local type, function, global-data, include, or link-time dependency is introduced by this chunk itself.

## Risks

- The line range starts mid-register. `MMEA5_GMI_RD_CLI2GRP_MAP1` is incomplete without the prior chunk, including earlier `CID16`-`CID28` shifts and the register comment.
- The line range ends mid-register. `MMEA5_DSM_CNTL2` lacks the remaining GMI write/page, IO, MAM, delay, and mask definitions that continue after this chunk.
- These macros compile even if a field is used with the wrong register address. The repeated `GMI`/`IO`, read/write, and `ADDRDEC0`/`ADDRDEC1`/`ADDRDEC2` layouts make copy/paste or generated-name mixups easy to miss in review.
- The header exposes only bit placement, not access semantics. Names such as `*_CNT`, `*_CLEAR`, `*_ENABLE_ERROR_INJECT`, `*_ENABLE_SINGLE_WRITE`, `*_HALTREQ_ON_ERROR`, and `*_ERREVENT_ON_ERROR` imply side effects or status behavior that must be confirmed in register documentation or in consumers.
- Many fields affect MMHUB arbitration, address decoding, fabric destination, interleave, harvest, credits, and throttling. Incorrect values could misroute memory traffic, starve clients, break chip-select mapping, or trigger fatal MMHUB errors.
- DSM and EDC controls are particularly sensitive: enabling injection or single-write DSM behavior accidentally could corrupt validation state, create artificial errors, or disturb normal memory-hub operation.
- The `L`-suffixed masks are plain integer constants. Consumers must still preserve reserved bits and use the correct register width and MMIO access ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `MMEA5_GMI_RD_CLI2GRP_MAP1`, including the comment and all earlier client group shifts.
- Previous chunk: needed to understand which MMEA5 register families immediately precede GMI client-to-group mapping and whether the same DRAM scheduling pattern appears before this GMI/IO segment.
- Next chunk: needed to complete `MMEA5_DSM_CNTL2` masks and any following DSM registers, especially the remaining error-inject delay controls.
- Next chunk: needed to determine whether DSM controls continue into additional counters, status, clear, or debug registers.
- External consumers: needed to identify which fields are programmed during normal MMHUB init, which are debug-only, which counters are read/clear-on-read or saturating, and which error-injection fields are gated by runtime debug paths.


### chunk_e4ed64e880d3_0013 lines 28267-30642

# Chunk Research: chunk_e4ed64e880d3_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 28267-30642

## Scope

This chunk is a middle slice of the generated MMHUB 1.7 shift/mask header. It contains C preprocessor constants for register bit positions (`__SHIFT`) and bit masks (`_MASK`) across the tail of the `MMEA5` block, L1 TLB status/performance counters, PCTL0 power/deep-sleep controls, ATC L2 controls, UTCL2/L2TLB and VM L2 controls, ECC/EDC controls, performance counters, and the start of VM context control registers.

The range is data-only header content: no functions, structs, enums, inline helpers, or executable statements are defined here. It has 2,180 visible `#define` lines. The chunk starts in the middle of the `MMEA5_DSM_CNTL2` register definition and ends in the middle of the `VM_CONTEXT10_CNTL` mask list, so both ends depend on adjacent chunks for complete per-register coverage.

## APIs And Data Defined

- The public API surface is a set of preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Consumers use these macros through register-field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `SOC15_REG_FIELD`, where the register and field tokens are pasted into these exact macro names.
- Every register block generally appears as a comment marker followed by all visible field shifts, then the corresponding masks. Single-field data registers use full-width masks such as `0xFFFFFFFFL`; multi-field controls use explicit bit ranges.

Major register groups visible in this chunk include:

- `MMEA5_*`: error injection, DSM controls, clock-gating controls, EDC mode/status/counters, address decode selection, and always-on miscellaneous controls. The chunk begins with the last `MMEA5_DSM_CNTL2` shifts/masks and includes complete `MMEA5_DSM_CNTL2A`, `MMEA5_CGTT_CLK_CTRL`, `MMEA5_EDC_MODE`, `MMEA5_ERR_STATUS`, `MMEA5_MISC2`, `MMEA5_ADDRDEC_SELECT`, `MMEA5_EDC_CNT3`, and `MMEA5_MISC_AON` definitions.
- `MC_VM_MX_L1_TLB[0-7]_STATUS`: per-L1-TLB busy and parity-error status fields.
- `MC_VM_MX_L1_PERFCOUNTER[0-3]_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI`: performance event selection, enable/clear, trigger, result select, low counter, high counter, and compare fields.
- `PCTL0_*`: page/power controller fields for global control, MMHUB deep-sleep request/override masks, per-slice DAGB busy configuration, per-slice deep-sleep allow bits, and UTCL2/slice miscellaneous controls. The per-slice blocks repeat for slices 0 through 5.
- `ATC_L2_*`: address translation cache L2 request counts, host request counts, cache invalidate modes, cache data registers, fragment sizes, status, clock-gating, memory light-sleep controls, DSM index/control registers for 4K/32K/2M caches, real-time group classes, and ATC L2 performance counters.
- `L2TLB_*` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status/performance counter fields and GPU virtual-address/VMID translation-assist request and response fields.
- `VM_L2_*`: VM L2 cache enable/control fields, invalidation controls, bank/cache sizing, dummy-page fault controls, protection fault controls/status/address/default-address fields, identity aperture/physical offset fields, group real-time classes, reserved-CID bank selection, cache parity controls, and clock/busy controls.
- `VML2_MEM_ECC_*`, `VML2_WALKER_MEM_ECC_*`, and `UTCL2_MEM_ECC_*`: ECC index, injection/control, count, write-counter, test-FUE, and status fields for VML2, VML2 walker, and UTCL2 memories.
- `UTCL2_EDC_MODE` and `UTCL2_EDC_CONFIG`: EDC/FED/FUE behavior and EDC disable fields.
- `MC_VM_L2_PERFCOUNTER[0-7]_CFG`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: VM L2 performance counter programming and result fields.
- `VM_CONTEXT0_CNTL` through the first part of `VM_CONTEXT10_CNTL`: VM context enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults. Contexts 0-9 are complete in this chunk; context 10 is incomplete at the end.

## Control Flow

There is no runtime control flow in this header slice. Its constants affect control flow indirectly when MMHUB driver code reads a register value, updates selected fields, and writes the value back.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub_1_7_offset.h` and this `mmhub_1_7_sh_mask.h` header.
2. Code reads or prepares a register value using SOC15 MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. Helpers such as `REG_SET_FIELD(tmp, VM_L2_CNTL, ENABLE_L2_CACHE, 1)` expand to this header's `VM_L2_CNTL__ENABLE_L2_CACHE_MASK` and `VM_L2_CNTL__ENABLE_L2_CACHE__SHIFT`.
4. The updated value is written back to hardware, or RAS/performance infrastructure uses `SOC15_REG_FIELD` entries to locate error counters and status bits.

Within the visible consumer, the fields from this chunk participate in VM L2 cache setup, TLB/cache invalidation, VM context programming, protection fault policy, clock-gating and memory light-sleep controls, and RAS counter/status reporting.

## State And Data Effects

- The chunk itself has no mutable software state and performs no IO.
- The constants describe hardware state layout for MMHUB registers. Incorrect values affect how later driver code interprets or modifies hardware state.
- Visible state domains include MMHUB ECC/EDC and RAS status, L1/L2 TLB status, ATC L2 cache and translation behavior, PCTL0 power/deep-sleep state, VM L2 cache/invalidation/protection-fault state, VM context enable/fault policy, and performance counter programming/results.
- Many blocks expose status bits (`BUSY`, `FOUND_PARITY_ERRORS`, `UCE`, `FED`, `MORE_FAULTS`) alongside control bits (`ENABLE_*`, `CLEAR_*`, `BYPASS`, `FORCE_*`, `INVALIDATE_*`). Consumers must respect which fields are write controls versus readback status.
- Several register families are repeated with identical field layouts across instances or memories, such as L1 TLB status registers 0-7, PCTL0 slices 0-5, ATC/L2/MC performance counter configs, and VM contexts. The repetition is part of the hardware ABI.

## Dependencies

- Direct local consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this file and the matching `mmhub_1_7_offset.h`.
- The matching offset header provides `reg...` register addresses; this chunk only provides field masks and shifts.
- The macros depend on SOC15 register helper conventions from the AMDGPU driver, especially token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_FIELD`, and register access helpers such as `RREG32_SOC15` and `WREG32_SOC15`.
- MMHUB RAS code paths in `mmhub_v1_7.c` use visible `MMEA5_EDC_CNT3` and `MMEA5_ERR_STATUS` fields in error counter/status tables.
- VM/GMC initialization paths in `mmhub_v1_7.c` use visible `VM_L2_CNTL`, `VM_L2_CNTL2`, `VM_L2_CNTL3`, `VM_L2_CNTL4`, `VM_L2_PROTECTION_FAULT_CNTL`, `VM_L2_PROTECTION_FAULT_CNTL2`, `VM_L2_PROTECTION_FAULT_STATUS`, and `VM_CONTEXT*_CNTL` fields.
- Clock-gating and memory light-sleep paths use visible `ATC_L2_MISC_CG` field masks.
- Closely related generated MMHUB and GC headers define similar field names with ASIC-specific prefixes or bit layouts; this file must remain aligned to MMHUB 1.7 rather than being normalized to another ASIC version.

## Risks And Invariants

- Exact macro spelling is an ABI for token-pasting helper macros. Renaming a register, field, `__SHIFT`, or `_MASK` token can break compilation even when the numeric value is unchanged.
- Shift/mask pairs must stay consistent. A mask that does not match its shift and field width can silently corrupt unrelated bits during `REG_SET_FIELD` updates.
- Many control registers contain adjacent one-bit and multi-bit fields. Off-by-one shifts in VM fault handling, cache invalidation, or ECC injection controls can enable interrupts, default-fault behavior, or test injection unexpectedly.
- Status and clear bits should not be treated interchangeably. Fields such as `CLEAR_ERROR_STATUS`, `CLEAR_ALL`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, and performance-counter `CLEAR` fields are command-like bits, while `BUSY`, `UCE`, `FED`, and parity/fault status fields are readback state.
- The repeated PCTL0 slice and VM context layouts invite copy/paste mistakes. Contexts 0-9 have identical visible layouts, and context 10 begins the same pattern, but this chunk does not include all of context 10's masks.
- Full-width masks such as `0xFFFFFFFFL` are intentional for address/data/counter fields. Validation scripts should not flag them as overly broad without register-specific context.
- `VM_L2_MM_GROUP_RT_CLASSES` expands 32 one-bit group fields across the word, while `ATC_L2_MM_GROUP_RT_CLASSES` uses a single full-width `GROUP_RT_CLASS` field. Treating similarly named RT-class registers as structurally identical would be wrong.
- This is a generated header. Manual edits risk diverging from the hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this range contain the start of `MMEA5_DSM_CNTL2`, including earlier field shifts. This chunk starts at `GMIWR_CMDMEM_SELECT_INJECT_DELAY__SHIFT`, so `MMEA5_DSM_CNTL2` is only partially visible here.
- The comment `//MMEA5_DSM_CNTL2B` appears with no fields in this chunk. Whether the register has no generated fields or fields appear elsewhere cannot be resolved from this slice alone.
- Lines after this range contain the rest of `VM_CONTEXT10_CNTL`, beginning after `VM_CONTEXT10_CNTL__PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK`, plus subsequent VM context registers and the remainder of the header.
- Register offsets, base-instance mapping, and absolute MMIO addresses are outside this chunk in `mmhub_1_7_offset.h` and SOC15 base-address machinery.
- Enumerated meanings for field values, for example performance event numbers, cache invalidate modes, DED modes, page-table depths, VM fault classes, and fragment sizes, are not defined in this chunk.
- Runtime ordering requirements for programming cache, TLB, PCTL, ECC, and VM context fields are established by AMDGPU MMHUB/GMC code, not by this generated mask header.


### chunk_218a222ed306_0014 lines 30643-32178

# Chunk Research: chunk_218a222ed306_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 30643-32178

## Scope

This chunk is the final slice of the generated AMD MMHUB 1.7 shift/mask header. It contains C preprocessor constants for MMHUB VM context, invalidation, SR-IOV/GPUIOV, ATS, memory aperture, clock-gating, and L1 TLB register fields. It has no executable code.

The range starts inside the `VM_CONTEXT10_CNTL` register group with only the tail mask definitions visible, covers complete groups through the shared VM decode blocks, and ends at the file-level `#endif`. Because the file ends here, there is no later chunk for this header; only the first register group in this slice is boundary-split.

## APIs And Data Defined

- Public API surface is 1,249 `#define` macros in the generated forms `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros include 620 shift definitions and 629 mask definitions. The mismatch is caused by the chunk beginning with nine remaining `VM_CONTEXT10_CNTL` mask macros whose matching shifts are above line 30643.
- `VM_CONTEXT11_CNTL` through `VM_CONTEXT15_CNTL` define per-VM context enable, page-table depth, page-table block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE` defines one bit per VM context 0-15 for disabling contexts.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM` define one-bit invalidation-engine semaphores.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ` define per-engine invalidation request fields: per-VMID request bitmap, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault-status-address clear, and request logging.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK` define per-engine acknowledgement fields: per-VMID invalidate acknowledgement bitmap and semaphore acknowledgement.
- `VM_INVALIDATE_ENG0_ADDR_RANGE_*` through `VM_INVALIDATE_ENG17_ADDR_RANGE_*` define logical page address range fields for invalidation, split across low and high registers. Low registers include `S_BIT` and `LOGI_PAGE_ADDR_RANGE_LO31`; high registers include `LOGI_PAGE_ADDR_RANGE_HI5`.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_BASE_ADDR_*` define low/high page directory entry fields for every VM context.
- `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_START_ADDR_*` define low/high logical page-number start boundaries for every VM context.
- `VM_CONTEXT0_PAGE_TABLE_END_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_*` define low/high logical page-number end boundaries for every VM context.
- The `mmhub_utcl2_vmsharedhvdec` address block defines per-VF framebuffer size/offset (`MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`), four MARC base/relocation/length regions, global and per-VF PCIe ATS controls, active PF/VF function identity, and XGMI GPUIOV enable bits for VF0-VF15 plus PF.
- The `mmhub_utcl2_vmsharedpfdec` address block defines PF/shared registers for framebuffer offset, system aperture default physical page address, default steering, virtual reset requests, memory power light-sleep timing, cacheable DRAM aperture, APT behavior, local HBM address aperture and lock, UTCL2 clock-gating timing/overrides, XGMI local framebuffer region/size, cacheable DRAM enable, and host mapping mode.
- The `mmhub_utcl2_vmsharedvcdec` address block defines FB location base/top, AGP top/bottom/base, system aperture low/high logical addresses, and `MC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enable, system access mode, unmapped aperture access, advanced driver model, ECO bits, memory type, and ATC enable.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time register metadata consumed by MMIO helper macros.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub_1_7_offset.h` for register addresses and this file for bitfield shifts/masks.
2. Driver code reads or writes a register using `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. Field helper macros such as `REG_SET_FIELD` token-paste the register and field names to resolve the `__SHIFT` and `_MASK` constants from this header.
4. Hardware state changes occur through the resulting MMIO operations, not through this header itself.

Visible consumers in `mmhub_v1_7.c` use this chunk's register families to get FB location, program VM context page-table base/start/end addresses, set AGP/system/default apertures, configure L1 TLB behavior, disable/re-enable the L1 TLB around GART changes, set invalidation address ranges, and initialize VM hub register offsets/distances.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes directly.
- It defines the bit layout used to manipulate MMHUB hardware state for VM context control, TLB invalidation, memory aperture routing, virtualization apertures, ATS enablement, and L1 TLB policy.
- VM context state includes context enable/disable bits, page table depth/block size, protection fault interrupt/default behavior, page directory base addresses, and logical page-number start/end boundaries for contexts 0-15.
- Invalidation state includes per-engine semaphores, per-VMID request and acknowledgement bitmaps, flush scope, L1/L2 invalidate controls, optional fault-status-address clearing, and logical page address range limits for engines 0-17.
- Virtualization state includes per-VF framebuffer size/offset fields, active function identity, PF/VF reset request bits, ATS enable bits for PF/global and VF0-VF15, and XGMI GPUIOV enable bits for every VF plus PF.
- Aperture and address-routing state includes FB base/top, AGP base/bottom/top, system aperture low/high/default addresses, cacheable DRAM and local HBM apertures, host mapping mode, default steering, and XGMI LFB region/size.
- Cache and translation state includes `MC_VM_MX_L1_TLB_CNTL` L1 TLB enable, system access mode, advanced driver model, memory type, unmapped aperture behavior, and ATC enable.
- Power/clock ancillary state includes memory light-sleep setup/hold and UTCL2 clock-gating delays, hysteresis, and software override fields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header directly with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`.
- The matching offset header provides `reg...` addresses. This chunk provides field positions and masks only.
- `mmhub_v1_7.c` depends on the register naming contract for token-pasted helpers such as `REG_SET_FIELD(tmp, MC_VM_MX_L1_TLB_CNTL, ENABLE_L1_TLB, 1)`, which requires `MC_VM_MX_L1_TLB_CNTL__ENABLE_L1_TLB__SHIFT` and `MC_VM_MX_L1_TLB_CNTL__ENABLE_L1_TLB_MASK`.
- Runtime behavior also depends on AMDGPU core helpers and state: `adev->gmc` aperture/page-table values, `adev->vmhub` distances, SR-IOV checks, `amdgpu_gmc_pd_addr`, `amdgpu_gmc_vram_mc2pa`, and SOC15 MMIO macros. Those consumers are outside this generated header.
- The authoritative source for these constants is the AMD ASIC register database/generation pipeline, not this hand-inspected chunk.

## Risks And Invariants

- Numeric shift and mask values are the core invariant. A one-bit error can compile cleanly but program the wrong VM context, invalidate the wrong VMID/range, expose the wrong aperture, or misconfigure ATS/TLB behavior.
- Macro spelling is API. Register and field tokens are used by token-pasting helper macros; renaming or normalizing generated names can break build-time resolution.
- Repeated families must preserve per-instance consistency. `VM_INVALIDATE_ENGn_*`, `VM_CONTEXTn_*`, `MC_VM_FB_SIZE_OFFSET_VFn`, and `VM_PCIE_ATS_CNTL_VF_n` are instance-specific and should not be mixed with another engine, VM context, or VF.
- Context-control protection-fault fields come in interrupt/default pairs for multiple fault classes. Consumers must program them coherently with broader VM fault policy.
- Invalidation request/acknowledgement and semaphore fields likely have ordering, polling, and completion semantics defined by hardware and driver code, not by this header.
- Address fields use different granularities and widths: some are full 32-bit low halves, some high halves are only 4 or 5 bits, some apertures are 24 or 30 bits, and MARC low fields start at bit 12. Callers must shift physical/logical addresses appropriately before field packing or direct writes.
- SR-IOV/GPUIOV fields affect PF/VF isolation and access routing. Incorrect VF enable, active function, reset request, or VF framebuffer offset values can cross tenant/function boundaries.
- The chunk starts mid-register at `VM_CONTEXT10_CNTL`; the apparent missing `VM_CONTEXT10_CNTL` shifts and earlier masks are chunk-boundary artifacts, not necessarily file defects.

## Unresolved Cross-Chunk References

- Lines before 30643 contain the beginning of `VM_CONTEXT10_CNTL`, including its comment, all shift definitions, and early masks through `PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK`.
- Earlier chunks contain `VM_CONTEXT0_CNTL` through most of `VM_CONTEXT10_CNTL`, plus VM L2, protection fault, and other MMHUB register field definitions used by the same `mmhub_v1_7.c` implementation.
- Register offsets for every `reg...` name are in `mmhub_1_7_offset.h`; this chunk cannot establish address spacing or register ordering by itself.
- The semantic sequencing for invalidation requests, acknowledgement polling, page-table programming, GART aperture setup, SR-IOV handling, and TLB/cache initialization is in `mmhub_v1_7.c` and related AMDGPU VM/GMC code, not in this generated header.
- Hardware reset defaults, legal field encodings, and side effects for fields such as `FLUSH_TYPE`, `SYSTEM_ACCESS_MODE`, `MTYPE`, `STU`, MARC controls, APT controls, and clock-gating overrides are not described in this chunk.

