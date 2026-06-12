# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cf0c8608fa9b_0001: lines 1-2368
- chunk_d67b53f4e878_0002: lines 2369-4726
- chunk_fc66e95db7c8_0003: lines 4727-7105
- chunk_b6319118ed14_0004: lines 7106-9464
- chunk_fa799c439eef_0005: lines 9465-11828
- chunk_47701a62965c_0006: lines 11829-14192
- chunk_be9ede91c5de_0007: lines 14193-16557
- chunk_51e2f2107586_0008: lines 16558-18907
- chunk_8097352c449c_0009: lines 18908-21251
- chunk_315e04cd3de1_0010: lines 21252-23614
- chunk_85bd9629f447_0011: lines 23615-25982
- chunk_9f549dbd0903_0012: lines 25983-28455
- chunk_29bd9c26886c_0013: lines 28456-30835
- chunk_c4baf2ff3004_0014: lines 30836-33187
- chunk_6bce65eead53_0015: lines 33188-35553
- chunk_1d1c0ccc2f3e_0016: lines 35554-37920
- chunk_33582e97f327_0017: lines 37921-40286
- chunk_2e778d538086_0018: lines 40287-42654
- chunk_ac6b19d5fdb9_0019: lines 42655-45068

## Synthesized Findings

### chunk_cf0c8608fa9b_0001 lines 1-2368

# Chunk Research: chunk_cf0c8608fa9b_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the beginning of the generated AMDGPU MMHUB 9.4.1 shift/mask header. It opens the include guard `_mmhub_9_4_1_SH_MASK_HEADER`, then defines preprocessor constants for MMHUB DAGB register bitfields. The covered address blocks are:

- `mmhub_dagb_dagbdec0`, fully covered in this chunk.
- `mmhub_dagb_dagbdec1`, partially covered through the first three `DAGB1_RD_CNTL_MISC` shift definitions.

The file exposes no C functions, structs, enums, or executable code in this range. Its API is a large macro namespace consumed by register programming code elsewhere in the AMD GPU driver.

## API Surface

The public interface in this chunk is made of `#define` constants with two naming forms:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major macro families in the `DAGB0` block:

- Read client controls `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: repeated fields for `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read global/config registers: `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, output max-burst and lazy-timer registers, CGTT clock-control registers, address-side client burst/timer registers, VC controls, miscellaneous credit controls, TLB credits, and pending/busy status registers.
- Write client controls `DAGB0_WRCLI0` through `DAGB0_WRCLI15`, mirroring the read client control field layout.
- Write global/config registers: `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write output max-burst/lazy-timer, write CGTT clock-control, write address/data DAGB burst/timer controls, write VC controls, write miscellaneous credit controls, data/misc credits, pending/busy status registers, GPU snoop override/value, delay controls, FIFO/credit status, and performance counter definitions.
- Reserved registers `DAGB0_RESERVE0` through `DAGB0_RESERVE13`, each exposing a full-width `RESERVE` field.

The `DAGB1` block begins at line 1706 and repeats the read-side `DAGB0` layout for another DAGB decoder instance. This chunk covers `DAGB1_RDCLI0` through `DAGB1_RDCLI15`, read global/config registers, read output burst/timer registers, CGTT controls, address client burst/timer registers, and VC0-VC7 controls before stopping inside `DAGB1_RD_CNTL_MISC`.

## Control Flow

There is no runtime control flow. The only compile-time flow is the include guard:

- Lines 21-22 open `_mmhub_9_4_1_SH_MASK_HEADER`.
- The matching `#endif` is outside this chunk because the full file is much larger.

All other content is unconditional macro definition. Including this header makes every macro in the range available to downstream code.

## State Modeled

These constants model hardware register state, not software-owned state. The bitfields describe:

- DAGB read/write client routing and throttling: virtual channel selection, TLB credit checking, urgency thresholds, bandwidth enable/value fields, and OSD limiting.
- Per-VC and per-client flow-control limits: storage credits, EA credits, max burst, lazy timer, max/min bandwidth, and outstanding request limits.
- Clock-gating and light-sleep overrides: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` fields for RD/WR, L1TLB, and ATCVM clock-control registers.
- Pending and busy status: full-width `BUSY` masks on ask/go/global-send/TLB/OARB/OSD pending registers.
- Write-side coherency/snoop controls: `DAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE`.
- Performance counter programming and results: `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER{0,1,2}_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.

The repeated field layouts imply indexed hardware clients, virtual channels, TLB slots, and DAGB decoder instances, but this header does not define the register addresses or the code that writes these fields.

## Dependencies

Direct dependencies in this chunk are minimal:

- The macros depend only on the C preprocessor and integer constant syntax.
- Numeric constants use `L` suffixes for masks, so consuming code should treat them as long integer constants before any narrowing to register-width types.
- Actual register addresses are expected from companion headers, commonly AMD generated offset headers for the same IP block, not from this chunk.
- Downstream AMDGPU code likely combines these masks/shifts with register access helpers, read-modify-write macros, or generated `REG_SET_FIELD`-style helpers.

No local includes appear in the covered range.

## Risks

- The file is generated-style data. Manual edits risk introducing subtle mask/shift mismatches that compile cleanly but program incorrect hardware bits.
- Repeated register families are nearly identical. Copy/paste or generation errors are hard to spot by review because `DAGB0`, `DAGB1`, read, write, client, VC, address, and data variants differ mostly by macro prefix.
- This chunk starts the include guard but does not close it; any consumer analysis must account for later chunks to verify the full header structure.
- The line range ends in the middle of the `DAGB1_RD_CNTL_MISC` register definition, so this chunk alone presents an incomplete API for that register.
- Full-width masks such as `0xFFFFFFFFL` may be signed on platforms where `long` is 32-bit. Kernel code normally handles this pattern, but tooling or external parsers should preserve C integer semantics.

## Unresolved Cross-Chunk References

- `DAGB1_RD_CNTL_MISC` continues after line 2368. This chunk only includes `STOR_POOL_CREDIT__SHIFT`, `EA_POOL_CREDIT__SHIFT`, and `IO_EA_CREDIT__SHIFT`; the remaining shift definitions and all masks for this register are in the next chunk.
- The remainder of `mmhub_dagb_dagbdec1`, additional MMHUB address blocks, and the closing include guard are outside this chunk.
- Register address macros for the names defined here are not visible in this header chunk and must be resolved from companion generated MMHUB register offset headers or downstream users.
- Semantic meaning of field values, reset defaults, valid ranges beyond mask widths, and sequencing requirements for programming these registers are not encoded here; those details must come from hardware documentation or driver call sites.


### chunk_d67b53f4e878_0002 lines 2369-4726

# Chunk Research: chunk_d67b53f4e878_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 2369-4726

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comments and `#define` constants, with no functions, structs, enums, includes, executable statements, or include-guard boundaries visible in this range.

The range defines 2,186 macros: 1,092 `__SHIFT` constants and 1,094 `_MASK` constants. The imbalance is caused by chunk boundaries: the range starts after several `DAGB1_RD_CNTL_MISC` shift definitions but includes their mask definitions, and it ends at the first `DAGB2_WR_VC2_CNTL` shift definition before the rest of that register's fields.

## APIs And Data Defined

The public API in this slice is the macro naming contract `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code and register helper macros can token-paste register and field names into these definitions, so exact spelling and numeric values are part of the hardware-facing ABI for this source tree.

The first section completes part of the `mmhub_dagb_dagbdec1` address block for `DAGB1`:

- Read-side tail fields for `DAGB1_RD_CNTL_MISC`, including pool credits, legacy coherency-control mode bits, `UTCL2_CID`, and read-return FIFO credits, followed by `DAGB1_RD_TLB_CREDIT`.
- Read pending/status masks for `DAGB1_RDCLI_ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, and `OSD_PENDING`.
- Write client controls `DAGB1_WRCLI0` through `DAGB1_WRCLI15`, each using the repeated client field layout for virtual channel, TLB-credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD.
- Write global controls for `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, write address/data/output DAGB configuration, max-burst and lazy-timer client tables, and CGTT clock-control registers for write, L1TLB write, and ATCVM write paths.
- Write virtual-channel controls `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`, with storage/EA credit, max/min bandwidth, OSD limiter, and max OSD fields.
- Write credit, pending, GPU snoop override, delay, miscellaneous control, FIFO status, credit-full status, performance counter, and reserve registers for `DAGB1`.

The second section begins the `mmhub_dagb_dagbdec2` address block for `DAGB2`:

- Read client controls `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, using the same per-client field layout as the visible `DAGB1_WRCLI*` block.
- Read global controls, GMI controls, read address/output DAGB max-burst and lazy-timer tables, read CGTT clock controls, L1TLB/ATCVM read clock controls, and read virtual-channel controls `DAGB2_RD_VC0_CNTL` through `DAGB2_RD_VC7_CNTL`.
- `DAGB2_RD_CNTL_MISC`, `DAGB2_RD_TLB_CREDIT`, and read pending/status registers.
- Write client controls `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, followed by write control, GMI, address/output/data DAGB, max-burst and lazy-timer tables, and write-side CGTT clock-control registers.
- Write virtual-channel controls `DAGB2_WR_VC0_CNTL` and `DAGB2_WR_VC1_CNTL`, plus the first field of `DAGB2_WR_VC2_CNTL`.

The repeated field layouts are significant. Per-client `RDCLI`/`WRCLI` registers pack 3-bit `VIRT_CHAN`, single-bit credit check and enable flags, 4-bit urgency thresholds, 8-bit max bandwidth, 3-bit min bandwidth, and 6-bit max OSD. VC control registers use storage and EA credit fields plus bandwidth/OSD limiter fields. Client max-burst and lazy-timer tables pack eight 4-bit client fields per register.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or access memory. These constants influence control flow only indirectly when compiled into AMDGPU MMIO programming, register decode, debug, or validation paths.

Typical consuming flow is:

1. `mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_offset.h`, `mmhub/mmhub_9_4_1_sh_mask.h`, and `mmhub/mmhub_9_4_1_default.h`.
2. AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15-style field metadata macros combine a register name and field name with the generated `__SHIFT` and `_MASK` constants.
3. Runtime code reads, writes, or decodes the matching MMIO register address from the offset header using the field layout from this header.

The hardware behaviors represented here are DAGB client arbitration, routing, credit accounting, clock-gating controls, pending/busy status, GPU snoop override, FIFO/credit status, and performance-counter selection/result controls. The behavior itself is implemented by hardware and by driver users outside this header.

## State And Data Effects

This chunk declares no mutable C state and performs no reads or writes. Its practical state effect is contractual: it describes how MMHUB 9.4.1 DAGB register values are packed into 32-bit fields.

The hardware state represented in this range includes:

- DAGB1 read miscellaneous credits and TLB credits.
- DAGB1 and DAGB2 per-client read/write QoS state, including virtual channel assignment, urgency thresholds, max/min bandwidth, TLB-credit checking, and OSD limiting.
- DAGB1 and DAGB2 DAGB max-burst and lazy-timer scheduling tables for output, address, and write-data paths.
- DAGB1 and DAGB2 CGTT clock-gating timing, hysteresis, override, and disable/enable fields for DAGB, L1TLB, and ATCVM paths.
- DAGB1 write credit pools and pending status, plus DAGB2 read pending status.
- DAGB1 global miscellaneous control, FIFO empty/full status, credit-full status, performance counters, and reserve registers.

Incorrect values in these macros would not alter local process state directly, but they can cause downstream code to program or decode the wrong hardware bits. In this chunk, that could affect request priority, bandwidth throttling, outstanding request limits, clock gating, credit accounting, GPU snoop behavior, or diagnostic counter reporting.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` directly includes this shift/mask header together with the matching MMHUB 9.4.1 offset and default headers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mmDAGB1_*` and `mmDAGB2_*` register addresses and base-index constants. This chunk only supplies bit positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many of the visible `DAGB1_*` and `DAGB2_*` registers.
- AMDGPU register helper macros depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling pattern.
- Sibling MMHUB generations contain similar `DAGB` layouts, but the MMHUB 9.4.1 values must remain generation-specific and paired with the 9.4.1 offset/default headers.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit shift or mask error can silently alter adjacent hardware fields.
- Macro names are API. Renaming fields or registers can break token-pasting users even when numeric values are unchanged.
- The shift/mask header must be used with the matching MMHUB 9.4.1 offset header. Mixing field definitions with another ASIC generation can compile cleanly while programming the wrong hardware contract.
- Repeated layouts must stay aligned across clients, VC instances, and DAGB instances. A generation or copy/paste drift in one of `DAGB1_WRCLI*`, `DAGB2_RDCLI*`, `DAGB2_WRCLI*`, or `*_VC*_CNTL` would be hard to detect from C type checking.
- Dense client tables such as `*_MAX_BURST0/1` and `*_LAZY_TIMER0/1` pack eight 4-bit client fields per register. Missing or shifted client entries would affect all higher client slots in that register.
- Status/pending and FIFO/credit-full masks are often full-width or dense bitmaps. Consumers need the paired hardware documentation or offset/default headers to interpret which client or subunit each bit represents.
- Manual edits are high risk because this file is generated hardware contract data. Regeneration or comparison with authoritative register specifications is safer than hand modification.

## Unresolved Cross-Chunk References

- The chunk starts inside `DAGB1_RD_CNTL_MISC`. Lines before 2369 contain the beginning of that register's shift definitions and the preceding `DAGB1_RD_VC7_CNTL` block.
- Earlier chunks contain the start of the `mmhub_dagb_dagbdec1` block, including `DAGB1_RDCLI*`, read global controls, read DAGB tables, read CGTT clock controls, and `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC7_CNTL`.
- This chunk begins the `mmhub_dagb_dagbdec2` block at line 3387, but only covers it through the first `DAGB2_WR_VC2_CNTL` shift macro.
- Lines after 4726 complete `DAGB2_WR_VC2_CNTL`, continue through `DAGB2_WR_VC3_CNTL` to `DAGB2_WR_VC7_CNTL`, and then define later `DAGB2` write credits, pending/status, miscellaneous, FIFO, performance counter, and reserve fields.
- The register addresses, default values, and all runtime programming paths for these fields are outside this chunk.


### chunk_fc66e95db7c8_0003 lines 4727-7105

# Chunk Research: chunk_fc66e95db7c8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 4727-7105

## Scope and Role

This chunk is a generated AMD MMHUB 9.4.1 register bitfield header segment. It contains preprocessor constants only: there are no functions, structs, enums, executable statements, or local include directives in the requested range.

The visible macros define register-field `_SHIFT` and `_MASK` constants for the DAGB decoder/register families. The range starts inside the `DAGB2_WR_VC2_CNTL` field list, completes the tail of `DAGB2`, contains a full `addressBlock: mmhub_dagb_dagbdec3` block for `DAGB3`, and ends inside the opening read-side control definitions for `DAGB4`.

## Visible APIs and Register Surface

- `DAGB2_WR_VC2_CNTL` tail at lines 4727-4741 completes the write virtual-channel 2 field definitions visible from the previous chunk: `EA_CREDIT`, max/min bandwidth enable/value fields, OSD limiter enable, `MAX_OSD`, and masks for those plus `STOR_CREDIT`.
- `DAGB2_WR_VC3_CNTL` through `DAGB2_WR_VC7_CNTL` define the same write virtual-channel control shape: `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, and `DAGB2_WR_MISC_CREDIT` expose write-side pool credits, IO EA credits, legacy coherency mode bits, UTCL2 client id, TLB0-TLB5 credits, data burst/dlock credits, atomic credit, dlock virtual-channel number, and OSD credits.
- `DAGB2_WRCLI_*_PENDING` and DBUS pending registers expose full-width `BUSY` masks for ask/go/global-send/TLB/OARB/OSD and DBUS ask/go paths. `DAGB2_WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE` expose full-width `ENABLE` fields.
- `DAGB2_DAGB_DLY`, `DAGB2_CNTL_MISC`, and `DAGB2_CNTL_MISC2` cover delay/client/position fields, EA virtual-channel remaps 0-7, bandwidth timing fields, urgent boost/halt, clock-gating disables, EA request busy disables, swap control, and RDRET FIFO perf/dlock credits.
- `DAGB2_FIFO_EMPTY`, `DAGB2_FIFO_FULL`, `DAGB2_WR_CREDITS_FULL`, and `DAGB2_RD_CREDITS_FULL` define status masks for FIFO and credit fullness/emptiness.
- `DAGB2_PERFCOUNTER_LO`, `DAGB2_PERFCOUNTER_HI`, `DAGB2_PERFCOUNTER0_CFG` through `DAGB2_PERFCOUNTER2_CFG`, and `DAGB2_PERFCOUNTER_RSLT_CNTL` define performance counter value, compare, selection, mode, enable/clear, trigger, clear-all, and stop-on-saturate controls.
- `DAGB2_RESERVE0` through `DAGB2_RESERVE13` are full-width reserve fields.
- `DAGB3_RDCLI0` through `DAGB3_RDCLI15` define read-client arbitration/configuration fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, high/low urgency thresholds, max/min bandwidth enable/value, OSD limiter enable, and `MAX_OSD`.
- `DAGB3_RD_CNTL`, `DAGB3_RD_GMI_CNTL`, and `DAGB3_RD_ADDR_DAGB` define read path clock/window, IO level, shared-VC, GMI credit/level/burst/lazy-timer, DAGB enable, jump-ahead, self-init disable, and `WHOAMI` fields.
- `DAGB3_RD_OUTPUT_DAGB_*`, `DAGB3_RD_ADDR_DAGB_MAX_BURST*`, and `DAGB3_RD_ADDR_DAGB_LAZY_TIMER*` define 4-bit packed VC/client burst and lazy-timer slots for VCs 0-7 and clients 0-15.
- `DAGB3_RD_CGTT_CLK_CTRL`, `DAGB3_L1TLB_RD_CGTT_CLK_CTRL`, and `DAGB3_ATCVM_RD_CGTT_CLK_CTRL` define clock-gating timing and override fields for read, L1TLB read, and ATCVM read paths.
- `DAGB3_RD_VC0_CNTL` through `DAGB3_RD_VC7_CNTL`, `DAGB3_RD_CNTL_MISC`, and `DAGB3_RD_TLB_CREDIT` mirror the virtual-channel, miscellaneous credit, and TLB credit structures used by other DAGB read/write paths.
- `DAGB3_RDCLI_*_PENDING` exposes full-width read-client pending/busy status for ask/go/global-send/TLB/OARB/OSD.
- `DAGB3_WRCLI0` through `DAGB3_WRCLI15`, `DAGB3_WR_CNTL`, `DAGB3_WR_GMI_CNTL`, and `DAGB3_WR_ADDR_DAGB` repeat the client arbitration, global control, GMI, and DAGB enable/jump-ahead layout for the write path.
- `DAGB3_WR_OUTPUT_DAGB_*`, `DAGB3_WR_ADDR_DAGB_*`, `DAGB3_WR_DATA_DAGB`, and `DAGB3_WR_DATA_DAGB_*` define write output, address DAGB, and data DAGB burst/lazy-timer controls over VCs and clients.
- `DAGB3_WR_VC0_CNTL` through `DAGB3_WR_VC7_CNTL`, `DAGB3_WR_CNTL_MISC`, `DAGB3_WR_TLB_CREDIT`, `DAGB3_WR_DATA_CREDIT`, and `DAGB3_WR_MISC_CREDIT` define write-side virtual-channel credits, pool/TLB/data/misc credits, legacy coherency mode bits, UTCL2 id, and RDRET FIFO credits.
- `DAGB3_WRCLI_*_PENDING`, DBUS pending, GPU snoop override/value, delay, miscellaneous controls, FIFO/credit status, performance counters, and reserve registers repeat the visible `DAGB2` tail pattern for the complete `DAGB3` block.
- `addressBlock: mmhub_dagb_dagbdec4` begins at line 6749. This chunk includes `DAGB4_RDCLI0` through `DAGB4_RDCLI15`, `DAGB4_RD_CNTL`, and the first four `DAGB4_RD_GMI_CNTL` shift macros before ending.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by register comments and address block comments.

The implicit use flow is compile-time register composition: driver code includes this header, selects a register field macro, shifts a value by `__SHIFT`, masks with `__MASK`, and combines the result with companion register address macros from generated offset headers. The repeated `DAGB{2,3,4}` and read/write/client suffixes indicate that external code can use the same bit layout across multiple DAGB instances and paths, but that generic behavior is not implemented in this chunk.

## State and Data Model

- The chunk models hardware register bitfields, not software-owned mutable state.
- Every visible register field is represented by one `_SHIFT` macro and one `_MASK` macro when the field is complete within the range. The only incomplete visible field group is `DAGB4_RD_GMI_CNTL`, where the line range ends after the shift macros and before the masks.
- Numeric values are 32-bit register bit positions and masks, usually emitted with an `L` suffix on masks.
- Client and VC packing is highly regular. VC/client max-burst and lazy-timer registers pack eight 4-bit fields per 32-bit register. Virtual-channel control registers pack credit, bandwidth, and OSD limiter fields into one word.
- Pending, snoop override, reserve, and counter-low registers frequently use full-width `0xFFFFFFFFL` masks, so callers must preserve intended access semantics from the hardware spec rather than assuming all full-width fields are safe writes.
- `DAGB3` is the only complete decoder block visible in this chunk. `DAGB2` and `DAGB4` are partial due to chunk boundaries.

## Dependencies

- This header depends on earlier/later parts of the same generated file for the include guard and for adjacent bitfield groups that are split by chunking.
- Register address macros are not defined here. The visible field macros pair with generated offset headers such as `mmhub_9_4_1_offset.h` or related MMHUB offset variants that define `regDAGB...` register addresses and base indices.
- Consumers depend on exact macro names; there is no typed API, namespace guard beyond macro prefixes, or compile-time validation that a `_SHIFT` and `_MASK` pair is used with the matching register.
- The field names encode AMD MMHUB/DAGB concepts such as EA/STOR credits, UTCL2 CID, GMI, ATCVM, L1TLB, OSD, DBUS, virtual channels, read/write clients, clock gating, and performance counters. Correct interpretation requires the hardware register specification or generated source database outside this chunk.
- Runtime read/modify/write behavior, reset sequencing, clock-gating policy, perf-counter programming, and debug/status polling are implemented elsewhere in the AMDGPU driver; this chunk only supplies constants.

## Risks and Invariants

- The range starts mid-register at `DAGB2_WR_VC2_CNTL`, so its `STOR_CREDIT__SHIFT` and earlier context are outside this chunk. The mask is visible, which can make a local-only parser report an apparent unmatched field.
- The range ends mid-register at `DAGB4_RD_GMI_CNTL`; masks and subsequent DAGB4 read/write fields are in the following chunk.
- Many groups are copy-patterned across DAGB instances, directions, and client numbers. A single generator or transcription error would be hard to detect by compilation unless a consumer references the missing or misspelled macro.
- Ad hoc scripts that infer field widths must compute them from masks, not from adjacent shifts, because some fields are separated by reserved bits and not all visible groups are complete.
- Full-width masks on pending, override, reserve, and counter registers are not evidence of identical semantics. Some are status fields, some may be control/override fields, and some are reserved placeholders.
- The macros do not encode access permissions, reset values, side effects, volatile behavior, or whether a field is read-only/write-only/write-one-to-clear. Any register access code must get that information from the hardware spec or higher-level driver tables.
- Mask literals use `L`; on unusual build environments where `long` width differs from expected kernel assumptions, consumers should still treat these as 32-bit register masks.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `DAGB2_WR_VC2_CNTL` and the earlier `DAGB2` read/write/client layout.
- The next chunk is needed to complete `DAGB4_RD_GMI_CNTL` and the rest of `DAGB4` read/write/control/status definitions.
- Companion offset macros for this same ASIC generation are outside this chunk and are required to map these bitfields to concrete MMIO register addresses.
- Driver call sites that use these fields for bandwidth programming, credit configuration, clock-gating control, perf-counter setup, pending polling, or debug dumps are outside this generated header.
- The generator source or hardware register database is not visible, so repeated layouts can be described but not independently validated from this chunk alone.


### chunk_b6319118ed14_0004 lines 7106-9464

# Chunk Research: chunk_b6319118ed14_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 7106-9464

## Scope

This chunk is a generated C preprocessor bitfield slice for AMD MMHUB 9.4.1 registers. It contains mask and shift constants only; there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts in the tail of `DAGB4_RD_GMI_CNTL`, immediately after that register's shift definitions from the previous chunk, continues through the rest of the `DAGB4` data-arbitration/global-buffer register fields, and then begins the `mmhub_ea_mmeadec0` address block. It ends at `MMEA0_ADDRNORM_LIMIT_ADDR5`; the matching `MMEA0_ADDRNORM_OFFSET_ADDR5` and later address-normalization controls are outside this requested range.

## APIs And Data Defined

- The public API surface is 2,182 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros define bit positions and bit masks for use with the matching MMHUB 9.4.1 offset/default headers and AMDGPU register access helpers.
- `DAGB4` visible state includes read-side address DAGB controls, output max-burst and lazy timers per VC0-VC7, clock-gating test/trim controls for RD/WR/L1TLB/ATCVM paths, client and VC arbitration controls, credit pools, pending/busy status bitmaps, FIFO/credit-full status, GPU snoop override bitmaps, DAGB delay injection, VC remapping, performance counters, and reserved 32-bit registers.
- `DAGB4_WRCLI0` through `DAGB4_WRCLI15` share a repeated field layout: virtual channel, TLB-credit check, high/low urgency thresholds, max/min bandwidth enables and values, OSD limiter enable, and max OSD.
- `DAGB4_RD_VC0` through `DAGB4_RD_VC7` and `DAGB4_WR_VC0` through `DAGB4_WR_VC7` share a repeated VC control layout: STOR/EA credits, max/min bandwidth gating, and OSD limit fields.
- `DAGB4` performance-counter definitions expose low/high counter fields, compare value bits, three per-counter config registers, and result control fields for select/start/stop/enable/clear/saturate behavior.
- `MMEA0_DRAM_*` and `MMEA0_GMI_*` definitions map client IDs to groups, groups to virtual channels, lazy accumulation delays/timeouts, CAM depths and reorder limits, page burst thresholds, and priority-aging/queuing/fixed/urgency/quantum fields.
- `MMEA0_GMI_RD_PRI_URGENCY_MASKING` and `MMEA0_GMI_WR_PRI_URGENCY_MASKING` define one-bit masks for CID0-CID31, giving per-client urgency masking on GMI read and write priority paths.
- `MMEA0_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, `LIMIT_ADDR0` through `LIMIT_ADDR5`, and visible offset registers for ranges 1 and 3 define address range validity, legacy MMIO-hole enable, interleave channel/die/socket/address selection, base and limit address fields, destination fabric ID fields, and high-address offset fields.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when included C code expands register-field helpers to read, write, or update MMIO registers.

The usual consuming flow is:

1. A MMHUB 9.4.1 implementation includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and often `mmhub_9_4_1_default.h`.
2. Code selects an offset macro such as `mmDAGB4_WRCLI0` or `mmMMEA0_ADDRNORM_BASE_ADDR0` from the offset header.
3. It combines field values with the shift/mask macros from this chunk, usually through register-update helpers or local bitfield packing.
4. MMIO writes program arbitration, credit, address-normalization, decode, or performance-counter state; MMIO reads decode status or counter fields using the same masks and shifts.

Bad field metadata changes runtime behavior without adding visible C control-flow changes: a wrong mask or shift can program the wrong bits while the source still compiles.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- It defines compile-time constants used to access mutable hardware state in the MMHUB data-arbitration global buffer (`DAGB4`) and MMEA0 memory decode/address-normalization blocks.
- `DAGB4` fields affect request arbitration, bandwidth windows, VC assignment/remapping, STOR/EA/TLB/data/misc credits, OSD limits, lazy timers, clock gating, pending/busy reporting, FIFO fullness, and performance-counter collection.
- `MMEA0_DRAM_*` and `MMEA0_GMI_*` fields affect how DRAM and GMI clients are grouped, routed to VCs, delayed/coalesced, prioritized, masked for urgency, and constrained by burst/CAM/reorder thresholds.
- `MMEA0_ADDRNORM_*` fields affect physical address range decoding and normalization: valid ranges, base/limit values, destination fabric IDs, high-address offsets, interleaving topology, and legacy MMIO-hole behavior.
- The full-width `*_PENDING`, `*_SNOOP_OVERRIDE`, reserve, counter-low, FIFO-full/empty, and urgency-mask registers expose bitmap-style state where each bit or all 32 bits are meaningful, depending on the register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_sh_mask.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; it supplies register addresses such as `mmDAGB4_WRCLI0`, `mmMMEA0_GMI_RD_PRI_URGENCY_MASKING`, and `mmMMEA0_ADDRNORM_BASE_ADDR0`.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`; visible related defaults include `mmDAGB4_WRCLI0_DEFAULT`, `mmMMEA0_GMI_RD_PRI_URGENCY_MASKING_DEFAULT`, and `mmMMEA0_ADDRNORM_BASE_ADDR0_DEFAULT`.
- AMDGPU MMIO helpers and register-update macros outside this header provide the actual access path. This chunk only supplies field constants.
- Closely related generated headers, such as `mmhub_1_8_0_sh_mask.h`, contain very similar `DAGB4` and `MMEA0` field layouts, but MMHUB 9.4.1 must be treated as the authoritative contract for this ASIC.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed shift or mask can silently target the wrong field while preserving macro names and successful compilation.
- Shift/mask pairs must remain consistent. For every visible complete field, the mask width and low bit must match the corresponding `__SHIFT` value.
- The requested range starts mid-register: lines 7106-7109 contain only `DAGB4_RD_GMI_CNTL` masks, while its shift definitions are in the previous chunk. A chunk-local validator must not flag those masks as orphaned without checking the previous range.
- The requested range ends immediately before `MMEA0_ADDRNORM_OFFSET_ADDR5`; address range 5 is therefore incomplete in this chunk compared with ranges 1 and 3, which include visible offset registers.
- Repeated layouts are intentional but fragile. `DAGB4_WRCLI0-15`, `DAGB4_RD/WR_VC0-7`, DRAM/GMI read/write groups, priority quantum registers, and CID0-CID31 masks depend on regular generated numbering.
- Address-normalization fields differ across MMHUB generations. In this chunk, base registers include channel, die, and socket interleave fields; older nearby headers may not, so cross-generation copying is risky.
- Full-width masks such as `0xFFFFFFFFL` are intentional for bitmap or reserve/counter fields and should not be reduced by generic "unused upper bits" cleanup.
- Manual edits are high risk because consumers use token-pasted macro names and generated register metadata. Regeneration from the hardware register source is safer than hand changes unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- `DAGB4_RD_GMI_CNTL__EA_CREDIT__SHIFT`, `LEVEL__SHIFT`, `MAX_BURST__SHIFT`, and `LAZY_TIMER__SHIFT` are immediately before line 7106 in the previous chunk.
- The rest of `MMEA0_ADDRNORM_*` after line 9464 is outside this chunk, including `MMEA0_ADDRNORM_OFFSET_ADDR5`, DRAM/GMI hole controls, non-power-of-two channel config, and later address-normalization fields.
- Register offsets and base indexes are outside this file in `mmhub_9_4_1_offset.h`; this chunk alone cannot form MMIO addresses.
- Reset/default values are outside this file in `mmhub_9_4_1_default.h`; this chunk does not say which fields are enabled by default.
- Runtime behavior and sequencing are in MMHUB implementation code such as `mmhub_v9_4.c` and related AMDGPU helpers; this generated header provides field definitions only.


### chunk_fa799c439eef_0005 lines 9465-11828

# Chunk Research: chunk_fa799c439eef_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 9465-11828

## Scope

This chunk is a middle slice of the generated MMHUB 9.4.1 shift/mask header. It is data-only C preprocessor content: every exported item in the requested range is a `#define` for a register bitfield shift or mask, grouped by comment headers naming the register.

The range begins at `MMEA0_ADDRNORM_OFFSET_ADDR5`, immediately after the corresponding base and limit address definitions from the prior chunk. It covers the rest of a large `MMEA0` address-normalization/address-decode and arbitration/control block, then starts a new address block comment, `addressBlock: mmhub_ea_mmeadec1`, for `MMEA1` DRAM arbitration fields. It ends inside `MMEA1_DRAM_WR_PRI_QUANT_PRI2`, after the first two threshold shift macros and before the remaining shifts and masks for that register.

## APIs And Data Defined

- The public API surface is 2,172 preprocessor constants: 1,087 `__SHIFT` macros and 1,085 `_MASK` macros.
- Macro names follow the generated field convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with register offsets from `mmhub_9_4_1_offset.h` and MMIO field helper macros.
- The chunk has 190 visible register/comment headers. It contains no include guard lines, functions, structs, enums, typedefs, or inline logic.
- Most fields are 32-bit register fields, represented by hexadecimal bit positions and masks with an `L` suffix.

Major visible register families include:

- `MMEA0_ADDRNORM*`: high-address offset enable/offset for address range 5, DRAM/GMI hole controls, non-power-of-two channel-size configuration, and global DRAM/GMI controls.
- `MMEA0_ADDRDEC_*`: bank/miscellaneous decode configuration, DRAM and GMI address hash controls, harvest enable bits for forced bank values, three repeated address-decoder instances `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`, plus `MMEA0_ADDRDEC_SELECT`.
- `ADDRDEC{0,1,2}` subfamilies: base addresses for `CS0`-`CS3` and `SECCS0`-`SECCS3`, masks for chip-select pairs, address geometry fields such as row/column/bank/rank counts, address-selection fields for bank, chip select, pseudo-channel, channel, bank group, and row-map selection.
- `MMEA0_IO_*`: IO read/write client-to-group maps for client IDs 0-31, combine-flush controls, group burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking per client ID, and quantum priority thresholds.
- `MMEA0_SDP_*`: arbitration controls for DRAM, GMI, and final SDP arbitration, per-traffic priority fields, credit counts, tag/VCC/VCD reserve fields, and request control overrides.
- `MMEA0_MISC`, `MMEA0_MISC2`, and `MMEA0_LATENCY_SAMPLING`: relative arbitration priority switches, early write-return enables per virtual channel, link-manager thresholds/delays, chip-select group swapping/burst limits, IO priority enable, return swap mode, and sampler filters for DRAM/GMI/IO/read/write/atomic/VC traffic.
- `MMEA0_PERFCOUNTER*`: low/high counter fields, compare value, two counter configuration registers, and result-control fields for counter select, triggers, enable, clear, and saturation behavior.
- `MMEA0_EDC*`, `MMEA0_DSM*`, `MMEA0_EDC_MODE`, and `MMEA0_ERR_STATUS`: error detection/correction counters, diagnostic single-write/error-injection controls, EDC mode bits, and SDP error status/clear/busy/FUE fields.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating/soft-stall/light-sleep override and delay/hysteresis fields.
- `MMEA1_DRAM_*`: the start of the second MMEA decode block's DRAM path, including read/write client-to-group maps, group-to-virtual-channel maps, lazy accumulation controls, CAM depth/reorder/refill controls, page-burst read/write limits, priority aging/queuing/fixed/urgency controls, and quantum priority threshold registers through the partial `MMEA1_DRAM_WR_PRI_QUANT_PRI2`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is through compile-time macro expansion in AMDGPU MMHUB code.

Typical consuming flow:

1. A MMHUB 9.4.1 implementation includes `mmhub_9_4_1_offset.h` and this shift/mask header.
2. Register-access helper macros use the offset macro to select a register and the `__SHIFT`/`_MASK` macros to pack, update, extract, or test individual fields.
3. Driver initialization or debug/performance paths write address-decode, arbitration, clock-gating, error, or performance registers using these constants.
4. Hardware state changes occur only in the consumers; this header only supplies the field layout contract.

Incorrect values here can redirect the later bit manipulation inside a correct MMIO register. That can be as damaging as a wrong register offset because a write may set reserved bits, leave required fields unchanged, or corrupt neighboring fields.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Constants in this range describe hardware state for MMEA address normalization, DRAM/GMI/IO address decoding, bank/channel/chip-select hashing, request arbitration, priority aging and urgency, credit/tag reservation, error accounting, diagnostic injection, and clock gating.
- Repeated `MMEA0_ADDRDEC0`, `MMEA0_ADDRDEC1`, and `MMEA0_ADDRDEC2` groups imply parallel decoder-channel state with near-identical field layouts. Consumers must preserve the instance number when selecting which channel to program.
- Repeated client mapping fields pack 16 two-bit client group assignments into each `*_CLI2GRP_MAP0` or `*_MAP1` register. `MAP0` covers `CID0`-`CID15`; `MAP1` covers `CID16`-`CID31`.
- Priority and arbitration registers usually use four traffic groups, with repeated `GROUP0`-`GROUP3` fields for read and write paths. The visible DRAM, GMI, IO, and MMEA1 DRAM paths share this pattern.
- Error and diagnostic fields are split by internal memory/queue names such as command memory, data memory, page memory, return tags, DRAM/GMI/IO read/write paths, SEC/DED counts, and injected delay/data selectors.

## Dependencies

- The directly paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk does not define register addresses by itself.
- Consumers need the AMDGPU register helper macros that understand the generated `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming pattern, such as field packing, masking, and register update helpers in the driver tree.
- The file belongs to the generated MMHUB ASIC register-header family. Nearby versions such as `mmhub_2_0_0_sh_mask.h` expose similar `MMEA0_*` layouts but not always identical field widths or register coverage, so cross-generation copy checks must be conservative.
- Runtime meaning depends on MMHUB/MMEA hardware documentation or the register database used to generate these headers. The source chunk exposes field names and bit positions, but not legal enum values, reset values, access permissions, or side effects.

## Risks And Invariants

- Shift/mask pairs are the core invariant. For each field, the mask must match the width implied by the field and the shift; mismatches compile cleanly but corrupt MMIO bit updates.
- Generated macro names are API. Token-pasting consumers require exact register and field spelling, including instance numbers, traffic path names (`DRAM`, `GMI`, `IO`), and suffixes (`CS01`, `CS23`, `SECCS01`, `SECCS23`).
- Repeated decoder blocks are easy to mis-edit. `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` have parallel groups where a single copied prefix or missing instance update can target the wrong hardware decoder.
- Several fields intentionally occupy full or nearly full 32-bit masks, for example address masks and XOR masks. Static checks that assume small fields may falsely flag these.
- Some fields are one-bit control enables next to multi-bit values with related names, such as harvest force enable/value pairs and error-injection enable/delay selectors. Using the value mask where an enable mask is expected would silently change hardware behavior.
- The line range starts and ends mid-logical register sequence. Chunk-local validation must account for the missing earlier `MMEA0_ADDRNORM_BASE_ADDR5` and `MMEA0_ADDRNORM_LIMIT_ADDR5` fields and the missing later `MMEA1_DRAM_WR_PRI_QUANT_PRI2` completion.
- Error-injection and EDC/DSM fields are high-risk if used outside diagnostic paths because they can alter error reporting or inject hardware faults.
- Clock-gating override bits in `MMEA0_CGTT_CLK_CTRL` can affect power/performance behavior if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before 9465 contain the start of the `MMEA0_ADDRNORM_BASE_ADDR5`/`LIMIT_ADDR5`/`OFFSET_ADDR5` address-range sequence and earlier `MMEA0` blocks. This chunk only sees the offset register for range 5.
- Lines after 11828 contain the remaining fields for `MMEA1_DRAM_WR_PRI_QUANT_PRI2`, beginning with `GROUP2_THRESHOLD__SHIFT`, `GROUP3_THRESHOLD__SHIFT`, and all threshold masks, followed by additional `MMEA1` GMI/IO/SDP/misc/perf/error definitions and the rest of the header.
- Field usage cannot be fully resolved from this chunk. The MMHUB 9.4.1 C implementation files, register-table macros, and any firmware/diagnostic paths that program MMEA registers are outside the requested range.
- Legal values for packed fields such as virtual channel, priority coefficients, urgency modes, arbitration modes, client group IDs, EDC modes, and error status encodings are not declared in this chunk.
- The generator source for `mmhub_9_4_1_sh_mask.h` is not visible here, so the authoritative reason for field omissions, reserved gaps, and differences from older MMHUB generations remains external.


### chunk_47701a62965c_0006 lines 11829-14192

# Chunk Research: chunk_47701a62965c_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 11829-14192

## Scope

This chunk is a generated-style AMD MMHUB 9.4.1 shift/mask header section for `MMEA1_*` registers. It contains only preprocessor constants: field `__SHIFT` values and matching `_MASK` values for 32-bit MMIO register bitfields. There are no C functions, structs, inline helpers, data objects, or runtime branches in this range.

The requested line range contains 2,364 physical lines, including 2,170 `#define` lines and 194 register comment headers. It starts in the middle of `MMEA1_DRAM_WR_PRI_QUANT_PRI2` and ends at the final mask for `MMEA1_PERFCOUNTER1_CFG`.

## APIs And Exposed Constants

The API surface is macro-only. Downstream code can compose and extract register fields by combining constants named:

- `MMEA1_<REGISTER>__<FIELD>__SHIFT`
- `MMEA1_<REGISTER>__<FIELD>_MASK`

Major groups in this chunk:

- DRAM write priority quantum tail: completes `MMEA1_DRAM_WR_PRI_QUANT_PRI2` and defines `MMEA1_DRAM_WR_PRI_QUANT_PRI3`, with four 8-bit `GROUP*_THRESHOLD` fields.
- GMI read/write client mapping and arbitration: `MMEA1_GMI_RD_CLI2GRP_MAP[0-1]`, `MMEA1_GMI_WR_CLI2GRP_MAP[0-1]`, group-to-VC maps, lazy request accumulation controls, CAM controls, page burst, priority aging, queuing, fixed priority, urgency, urgency masking, and priority quantum registers.
- Address normalization: `MMEA1_ADDRNORM_BASE_ADDR[0-5]`, `LIMIT_ADDR[0-5]`, odd-range `OFFSET_ADDR[1,3,5]`, DRAM/GMI hole controls, non-power-of-two channel config, and global controls. These describe address-range validity, legacy MMIO holes, interleave dimensions, destination fabric IDs, high-address offsets, and channel-space sizing.
- Address decode and hashing: `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, DRAM/GMI address hash registers for banks, pseudo-channel, chip-select, and harvest enable, plus repeated `MMEA1_ADDRDEC[0-2]_*` decode blocks for base addresses, address masks/config/selectors, column selectors, and row-mapping selectors for primary and secondary chip-select pairs.
- IO read/write arbitration: `MMEA1_IO_RD_CLI2GRP_MAP[0-1]`, `MMEA1_IO_WR_CLI2GRP_MAP[0-1]`, combine flush controls, group burst, priority age/queuing/fixed/urgency/masking, and priority quantum registers.
- SDP arbitration and credits: `MMEA1_SDP_ARB_DRAM`, `MMEA1_SDP_ARB_GMI`, `MMEA1_SDP_ARB_FINAL`, DRAM/GMI/IO group priorities, SDP tag/response credits, tag reserve, VCC/VCD reserve, and request controls.
- Miscellaneous behavior and observability: `MMEA1_MISC`, `MMEA1_LATENCY_SAMPLING`, `MMEA1_PERFCOUNTER_LO`, `MMEA1_PERFCOUNTER_HI`, `MMEA1_PERFCOUNTER0_CFG`, and `MMEA1_PERFCOUNTER1_CFG`.

Repeated field layout patterns are important API contracts. Client-to-group maps pack 16 2-bit `CID*_GROUP` fields per register. Group-to-VC maps pack four 3-bit VC selectors. Priority and quantum registers commonly pack four 8-bit group fields or eight 4-bit read/write group priorities. Address decode selectors pack multiple 4-bit or 5-bit address-bit selectors into a single 32-bit register.

## Control Flow

There is no executable control flow in this chunk. The implied control flow occurs in consumers:

1. Include `mmhub_9_4_1_sh_mask.h` with the corresponding offset and default headers.
2. Read or construct a 32-bit register value.
3. Use these masks and shifts to set, clear, or extract fields.
4. Write values to MMHUB registers through AMDGPU/SOC15 register access helpers.

The constants therefore influence hardware programming paths indirectly. A wrong mask or shift can alter MMHUB arbitration, address decoding, or performance-counter behavior even though this header itself has no runtime statements.

## State Modeled

The modeled state is MMHUB `MMEA1` hardware register state. The chunk describes bit-level state for:

- Traffic classification: read/write clients mapped to groups for GMI and IO.
- Arbitration behavior: age thresholds, urgency, fixed priority, quantum thresholds, burst limits, early switching, chain breaking, and read/write switching policy.
- Virtual-channel assignment and resource reservation: group-to-VC maps, SDP tag limits, reserved tags, VCC/VCD credits, and early write-return enable bits.
- Address translation/normalization: active ranges, base/limit addresses, interleave count, socket/die/channel selection, MMIO/DRAM holes, non-power-of-two channel sizing, global address normalization enable/offset fields.
- Address decode: bank masks, bank group settings, pseudo-channel/channel/chip-select masks, hash source bits, harvest masks, base addresses per chip select, address masks, row/column/bank selectors, row-map selectors, and row-MSB inversion fields.
- Observability: latency sampling filters and two MMHUB performance counter configuration/register-value fields.

All state represented here is external hardware state; the C preprocessor macros do not allocate or mutate software state.

## Dependencies

This header depends on the include guard declared earlier in the file and is paired with:

- `mmhub_9_4_1_offset.h`, which supplies register addresses such as `mmMMEA1_*`.
- `mmhub_9_4_1_default.h`, which supplies reset/default values for the same register family.
- AMDGPU MMHUB implementation code, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this header with the offset/default headers.

The macros also depend on naming consistency with generated register specs. The `MMEA1_*` prefix distinguishes these fields from adjacent MMHUB address blocks in the same header and from other ASIC generations.

## Risks

- Boundary risk: line 11829 starts after the first two `MMEA1_DRAM_WR_PRI_QUANT_PRI2` shift macros and after its comment header. A per-file merge must combine this with the previous chunk to reconstruct the full register definition.
- Hardware programming risk: masks and shifts are unchecked constants. Any transcription or generation error can silently program the wrong bits and affect memory routing, address decode, arbitration fairness, or hardware performance counter setup.
- Repetition risk: many register families repeat nearly identical layouts across read/write, DRAM/GMI/IO, `ADDRDEC[0-2]`, chip-select pairs, and secondary chip-select pairs. Copy/paste or generator drift can be hard to spot during review.
- Width/sign risk: masks use `L`-suffixed constants including high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`. Consumers should use unsigned-width-aware operations where needed to avoid sign-extension surprises on platforms where `long` interpretation matters.
- Semantic risk: field names expose hardware concepts but not value enumerations. For example, interleave counts, VC selectors, priority modes, dynamic link manager modes, and performance modes require external register documentation or driver conventions to interpret valid values.

## Unresolved Cross-Chunk References

- Previous chunk: `MMEA1_DRAM_WR_PRI_QUANT_PRI2` begins at line 11826, while this chunk starts at line 11829. The missing local context includes the comment header plus `GROUP0_THRESHOLD__SHIFT` and `GROUP1_THRESHOLD__SHIFT`.
- Previous chunk: adjacent DRAM read/write priority and urgency definitions before `MMEA1_DRAM_WR_PRI_QUANT_PRI2` are needed to compare DRAM arbitration layout symmetry with the GMI and IO groups covered here.
- Next chunk: line 14193 starts `MMEA1_PERFCOUNTER_RSLT_CNTL`; this chunk stops at `MMEA1_PERFCOUNTER1_CFG__CLEAR_MASK`. Performance-counter result control semantics are therefore incomplete here.
- Whole-file context: the file begins with other address blocks and ends with VML2 performance counter definitions. Those surrounding chunks are needed to determine whether `MMEA1` field layouts are mirrored elsewhere or used as a generated schema pattern.


### chunk_be9ede91c5de_0007 lines 14193-16557

# Chunk Research: chunk_be9ede91c5de_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 14193-16557

## Scope

This chunk is a generated-style C preprocessor section from the AMD MMHUB 9.4.1 shift/mask register header. It contains register comments and `#define` constants only. There are no functions, structs, enums, includes, executable statements, or include-guard boundaries in this range.

The range defines 2,171 macros across 191 visible register names: 1,086 `__SHIFT` constants and 1,085 `_MASK` constants. The one-count imbalance is because the requested line range ends inside `MMEA2_IO_WR_CLI2GRP_MAP0`, after the `CID14_GROUP_MASK` definition and before the matching `CID15_GROUP_MASK` line. The API pattern is the normal AMD register-field contract: `REGISTER__FIELD__SHIFT` provides the low bit position, and `REGISTER__FIELD_MASK` provides the packed 32-bit field mask.

## APIs And Data Defined

The opening portion completes late `MMEA1` field metadata:

- `MMEA1_PERFCOUNTER_RSLT_CNTL` result-control fields for selecting a performance counter, start/stop trigger bytes, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- `MMEA1_EDC_CNT`, `MMEA1_EDC_CNT2`, and `MMEA1_EDC_CNT3` error-detection count fields for DRAM, GMI, IO, read-return/write-return tag memories, page memories, and `MAM_D0MEM` through `MAM_D3MEM`. These distinguish SEC, DED, and SED count fields depending on memory path.
- `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A` error-injection and DSM controls, including irritator data, single-write enables, error-inject enables, delay selection, and inject delay for DRAM/GMI/IO command/data/page memories.
- `MMEA1_CGTT_CLK_CTRL` clock-gating timing and override fields: on delay, off hysteresis, spare bitfields, low-power-state override, soft stall overrides, and soft overrides for write/read/return/register paths.
- `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, `MMEA1_MISC2`, and `MMEA1_ADDRDEC_SELECT` fields for EDC mode, error status clearing/reporting, arbitration/priority swaps, burst limits, and DRAM/GMI address-decoder channel ranges.

Most of the chunk is the `mmhub_ea_mmeadec2` address block for `MMEA2`. It defines the second MMEA address decoder's DRAM, GMI, address-normalization, address-decode, and IO field layouts:

- DRAM client routing and QoS registers: `MMEA2_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA2_DRAM_WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy accumulation thresholds/timeouts, CAM depth and reorder limits, page-burst limits, aging coefficients, queuing coefficients, fixed priority coefficients, urgency coefficients/modes, and quantized priority thresholds.
- GMI equivalents for the same routing and QoS families, plus `MMEA2_GMI_RD_PRI_URGENCY_MASKING` and `MMEA2_GMI_WR_PRI_URGENCY_MASKING`, which expose one mask bit for each client ID 0-31.
- Address-normalization registers `MMEA2_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, corresponding `LIMIT_ADDR` registers, offset registers for ranges 1/3/5, DRAM/GMI hole controls, non-power-of-two channel config, and DRAM/GMI global hash interleave controls.
- Address-decode configuration: `MMEA2_ADDRDEC_BANK_CFG`, `MMEA2_ADDRDEC_MISC_CFG`, DRAM/GMI address hash registers for banks 0-5, PC/PC2, CS0/CS1, and harvest-enable fields.
- Three repeated decoder instances, `MMEA2_ADDRDEC0`, `MMEA2_ADDRDEC1`, and `MMEA2_ADDRDEC2`, each with base-address fields for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23/SECCS01/SECCS23, address config and selector fields, bank5 selector fields, low/high column selectors, and row-memory selector fields.
- IO client routing starts at the end of the chunk: `MMEA2_IO_RD_CLI2GRP_MAP0/1` is complete, while `MMEA2_IO_WR_CLI2GRP_MAP0` is incomplete at the line boundary.

These macros are an exported source-level API for consumers that use token-pasting register helpers. Exact names such as `MMEA2_ADDRDEC1_COL_SEL_HI_CS23__COL15_MASK`, `MMEA2_GMI_RD_PRI_URGENCY_MASKING__CID31_MASK`, and `MMEA1_EDC_CNT2__MAM_D3MEM_DED_COUNT_MASK` are semantically significant.

## Control Flow

There is no local runtime control flow. This header section does not branch, loop, call functions, or access memory. Its constants influence driver behavior only when other C files compile them into register read/modify/write or decode expressions.

Typical consuming flow is:

1. MMHUB 9.4 driver code includes `mmhub_9_4_1_offset.h` for register addresses and `mmhub_9_4_1_sh_mask.h` for field positions/masks.
2. Helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent AMDGPU register helpers token-paste a register and field name into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
3. Runtime code reads, writes, clears, or reports MMIO register state using the paired offset and field metadata.

Within this chunk, the field families describe hardware-controlled behavior for MMEA performance counters, RAS/EDC reporting and injection, clock-gating overrides, memory-routing QoS, address normalization, address hashing, chip-select decode, and per-client grouping/masking.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. Its effect is contractual: it describes how MMHUB 9.4.1 hardware packs fields into 32-bit register values.

The represented hardware state includes:

- MMEA1 counter control, EDC count accumulation, error status flags, clear bits, fatal/uncorrectable error behavior, and DSM/error-injection controls.
- Clock-gating and low-power override state for MMEA1 paths.
- DRAM and GMI request routing, virtual-channel assignment, lazy accumulation policy, CAM depth/reorder behavior, burst limits, and priority scheduling coefficients.
- Per-client urgency masking for GMI read and write traffic.
- Address range validity, base/limit/offset values, interleave dimensions, destination fabric ID, hole handling, non-power-of-two channel spaces, and global hash interleave enables.
- Address decode topology for bank groups, row/column/bank selectors, chip-select enable/base/mask values, row-memory selection, channel bit selection, row-MSB inversion, hash XOR controls, and harvest force controls.
- IO read client grouping and the beginning of IO write client grouping.

Incorrect constants here would not directly corrupt process memory in this header, but consumers could program or decode the wrong hardware bits. In this chunk that could affect memory address routing, chip-select decode, QoS priority, clock/power behavior, RAS accounting, error injection, or error-status clearing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes both `mmhub/mmhub_9_4_1_offset.h` and `mmhub/mmhub_9_4_1_sh_mask.h`; visible users rely on `SOC15_REG_FIELD` for MMEA EDC/status tables.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies matching register address and base-index macros. This chunk supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies defaults for many register names in this family, including address-normalization and IO client-map defaults, but defaults are not defined in this chunk.
- AMDGPU SOC15 register helper macros are required to turn these macro names into usable bit extraction and field-setting expressions.
- Sibling MMHUB generated headers, including `mmhub_1_7_sh_mask.h` and other MMHUB 9.x files, contain similar MMEA field families. They are useful for comparison, but this file is the MMHUB 9.4.1-specific hardware contract.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit shift or mask error can silently target a neighboring hardware field while compiling cleanly.
- Macro spelling is API. Token-pasting users depend on exact register and field names; renaming or normalizing suffixes such as `DRAMRD`, `GMIWR`, `SECCS`, `CS01`, `CS23`, `RD`, `WR`, or `CIDn` would break consumers or select the wrong field.
- Shift/mask pairs must remain consistent. A field's mask must cover the bit range implied by its shift and width.
- Repeated families must stay aligned. The `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` blocks are nearly identical; generation drift in only one decoder instance would be hard to detect from compilation alone.
- Dense CID layouts are especially sensitive. Client map registers use packed 2-bit fields, while urgency masks use one bit per CID; missing or displaced entries alter every higher client's routing or priority interpretation.
- Address decode fields are hardware-generation-specific. Reusing these MMHUB 9.4.1 masks with offsets or defaults from another generation can produce valid C that programs an invalid hardware contract.
- Boundary truncation matters for chunk consumers: this report's range intentionally excludes `MMEA2_IO_WR_CLI2GRP_MAP0__CID15_GROUP_MASK` at line 16558, so this chunk alone does not contain the complete register definition.

## Unresolved Cross-Chunk References

- Lines before 14193 contain the preceding `MMEA1_PERFCOUNTER1_CFG` field definitions. This chunk starts at `MMEA1_PERFCOUNTER_RSLT_CNTL`, so the full MMEA1 performance-counter family requires the previous chunk.
- Earlier chunks also contain preceding MMEA1 register groups and any file-level include guards, license text, includes, and generation comments.
- The `mmhub_ea_mmeadec2` address block begins at line 14486 in this chunk, but equivalent earlier/later address blocks and surrounding MMEA register families are outside this line range.
- The line range ends inside `MMEA2_IO_WR_CLI2GRP_MAP0`; line 16558 completes the missing `CID15_GROUP_MASK`, and line 16559 begins `MMEA2_IO_WR_CLI2GRP_MAP1`.
- Runtime programming paths, register offsets, reset defaults, and hardware documentation that give legal value ranges or sequencing requirements are outside this chunk.


### chunk_51e2f2107586_0008 lines 16558-18907

# Chunk Research: chunk_51e2f2107586_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 16558-18907

## Scope

This chunk is a generated AMD MMHUB 9.4.1 register shift/mask header slice. It contains preprocessor constants only, with no executable C code. The exported API shape is the generated register-field naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Within the requested line range there are 2,179 `#define` constants. The slice starts inside the `MMEA2_IO_WR_CLI2GRP_MAP0` register group, continues through the rest of the visible `MMEA2` IO/arbitration/RAS/debug/address-decoder fields, introduces the `mmhub_ea_mmeadec3` address block, and then covers a large portion of `MMEA3` DRAM/GMI arbitration plus address normalization/address decode fields. It ends inside `MMEA3_ADDRDEC0_COL_SEL_LO_CS23`, before that register's remaining masks.

## Register Groups

Visible `MMEA2` groups:

- IO write client-to-group mapping continuation: the first visible line is `MMEA2_IO_WR_CLI2GRP_MAP0__CID15_GROUP_MASK`; the complete `MMEA2_IO_WR_CLI2GRP_MAP1` group follows for CIDs 16-31.
- IO combine, burst, and priority policy: `MMEA2_IO_RD_COMBINE_FLUSH`, `MMEA2_IO_WR_COMBINE_FLUSH`, `MMEA2_IO_GROUP_BURST`, age/queue/fixed/urgency priority coefficients, urgency masking for CIDs 0-31, and quantum priority thresholds for reads/writes.
- SDP arbitration and priorities: `MMEA2_SDP_ARB_DRAM`, `MMEA2_SDP_ARB_GMI`, `MMEA2_SDP_ARB_FINAL`, `MMEA2_SDP_DRAM_PRIORITY`, `MMEA2_SDP_GMI_PRIORITY`, `MMEA2_SDP_IO_PRIORITY`, credits, tag reserves, VCC/VCD reserves, and request control.
- Miscellaneous, latency, performance, and RAS/error controls: `MMEA2_MISC`, `MMEA2_LATENCY_SAMPLING`, `MMEA2_PERFCOUNTER_*`, `MMEA2_EDC_CNT`, `MMEA2_EDC_CNT2`, `MMEA2_EDC_CNT3`, `MMEA2_DSM_CNTL*`, `MMEA2_CGTT_CLK_CTRL`, `MMEA2_EDC_MODE`, `MMEA2_ERR_STATUS`, `MMEA2_MISC2`, and `MMEA2_ADDRDEC_SELECT`.

Visible `MMEA3` groups begin at the comment `addressBlock: mmhub_ea_mmeadec3`:

- DRAM arbitration: `MMEA3_DRAM_RD/WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency, and quantum priority thresholds.
- GMI arbitration: `MMEA3_GMI_RD/WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency, urgency masking for CIDs 0-31, and quantum priority thresholds.
- Address normalization and decode: `MMEA3_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, high-address offset registers for ranges 1/3/5, DRAM/GMI hole controls, non-power-of-two channel configs, bank/misc decode configuration, DRAM and GMI hash selectors, harvest enables, and the start of `MMEA3_ADDRDEC0_*` chip-select address decode fields.
- Chip-select address decode: base addresses for primary and secondary CS0-CS3, address masks for CS01/CS23 and secondary CS pairs, address geometry config for CS01/CS23, bank/row selectors, bank5 selectors, complete low-column selector for CS01, and a partial low-column selector for CS23.

## APIs And Data Contract

The constants are the local compile-time API for MMHUB register field access. They do not define register addresses themselves; those are paired from companion headers such as `mmhub_9_4_1_offset.h`. Consumers typically use helper macros such as `SOC15_REG_FIELD()` with these names, relying on the generated spelling to concatenate register and field names into mask/shift constants.

Important field contracts in this slice include:

- Client routing fields map client IDs into four request groups. The repeated map registers pack 16 two-bit group fields per register, covering CIDs 0-31 when combined with adjacent chunks.
- Group-to-VC and priority fields express request scheduling policy. The visible fields include group VC selection, aging rates, age coefficients, queuing/fixed/urgency coefficients, urgency modes, urgency per-CID masks, and quantum priority thresholds.
- Burst, lazy, CAM, and combine controls model hardware buffering and ordering behavior: timer fields, forward-combine-only bits, low/high read/write burst limits, reorder limits, chain/refill behavior, request accumulation thresholds/timeouts, and idle maximums.
- SDP fields configure arbitration between DRAM, GMI, and IO request paths, including weights, enable bits, burst timers, credits, tag reserves, VCC/VCD reserves, and request control knobs.
- RAS/error fields expose correctable/uncorrectable counter slices and injection controls. `MMEA2_EDC_CNT*` and `MMEA2_EDC_MODE/ERR_STATUS` are visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, where they feed RAS block/error tables.
- Address normalization and decode fields describe memory range validity, interleaving, base/limit addressing, legacy MMIO holes, fabric destinations, high-address offsets, channel/die/socket selection, bank masks, hash XOR controls, harvest forcing, CS enable/base/mask/config, and column/bank/row bit selection.

## Control Flow

There is no runtime control flow in this chunk. The only processing is C preprocessor substitution at compile time.

The practical downstream flow is:

1. MMHUB 9.4.1 driver code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and often `mmhub_9_4_1_default.h`.
2. Register access code selects an MMHUB register address from the offset header.
3. Field helper macros combine an input value with the matching `*_SHIFT` and `*_MASK` constants from this header.
4. Hardware state changes occur through MMIO reads/writes in the caller; this header only supplies field layout constants.

The only visible dependency on execution order is external: programming arbitration, address decode, EDC, and DSM fields must follow hardware sequencing rules not encoded in this generated header.

## State And Semantics

This chunk defines immutable compile-time constants. It does not allocate memory, declare objects, define structs, or maintain local state.

The semantic state modeled by these constants is hardware state:

- IO scheduling state: client grouping, combine flush timers, group burst limits, priority aging, queuing, fixed priority, urgency behavior, urgency masking, and quantum thresholds.
- SDP arbitration state: DRAM/GMI/final arbitration controls, priorities for DRAM/GMI/IO paths, credits, tag and VC reserve values, and request control.
- MMHUB RAS and diagnostic state: EDC counters for command/data/page/tag memories, EDC mode, error status, DSM error injection controls, latency sampling selection, perf counter selection/mode/results, and CGTT clock override/delay fields.
- MMEA3 memory routing state: DRAM/GMI arbitration and priority state, normalized address ranges, hole handling, non-power-of-two channel handling, address hash XOR fields, harvest force bits, and chip-select address decode geometry.

Many field families are structurally repeated. Examples include read/write variants of DRAM, GMI, and IO priority registers; `MAP0`/`MAP1` CID packing; DRAM versus GMI hash groups; primary versus secondary chip-select base address groups; and CS01 versus CS23 decode selectors. The repetition is part of the ABI: consumers must use the exact generated register prefix rather than treating similar groups as interchangeable.

## Dependencies

Direct compile-time dependencies are minimal: this file only requires C preprocessor support and its surrounding include guard.

Meaningful use depends on:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` for matching `mmMMEA2_*` and `mmMMEA3_*` register addresses and base-index definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` for reset/default register values, such as defaults for registers visible in this slice.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this header and uses visible `MMEA2_EDC_CNT*`, `MMEA2_ERR_STATUS`, `MMEA3_EDC_CNT*`, and `MMEA3_ERR_STATUS` field macros in RAS/error handling tables.
- SOC15 register helper macros, especially helpers that concatenate register and field names or apply masks/shifts to MMIO values.
- The generated ASIC register specification. The header contains numeric bit layouts but no semantic validation, value enumerations, or sequencing rules.

## Risks And Edge Cases

- The requested range starts mid-register: line 16558 is only the `CID15` mask from `MMEA2_IO_WR_CLI2GRP_MAP0`. The shifts and masks for CIDs 0-14 are in the previous chunk.
- The requested range ends mid-register: `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` is incomplete here. Lines 18896-18907 include shifts for `COL0`-`COL7` and masks only through `COL3`; masks for `COL4`-`COL7` are in the next chunk.
- The `MMEA2_IO_RD_COMBINE_FLUSH` and `MMEA2_IO_WR_COMBINE_FLUSH` field at bit 16 is named `FORWARD_COMB_ONLY` in this header. Nearby generated MMHUB variants use a `COMB_MODE` field at the same position with a wider mask, so cross-version consumers must not assume identical field names or widths.
- High-bit masks such as `0x80000000L`, wide masks such as `0xFFFFFFFFL`, and full-upper masks such as `0xFFFFFFFEL` require unsigned register handling in callers. Signed intermediate values can misbehave when composing or comparing register fields.
- Several fields are control/status or write-one-action style by naming, including `CLEAR`, `CLEAR_ALL`, `CLEAR_ERROR_STATUS`, EDC/DSM injection controls, and clock override bits. Read/modify/write helpers must preserve unrelated bits and avoid accidentally triggering side effects.
- RAS counter fields are narrow packed counters, commonly two bits per memory/error source. Incorrect masks can silently attribute an error to the wrong memory block or severity.
- Address decode fields directly affect memory routing. Bad base, limit, mask, hash, channel, bank, chip-select, or column selector fields can route requests incorrectly or make memory ranges unreachable.
- The generated macro namespace is large and repetitive. Off-by-one mistakes in CID, group, bank, chip-select, or DRAM-versus-GMI prefixes compile cleanly but target a different hardware field.

## Unresolved Cross-Chunk References

- Previous chunk: completes `MMEA2_IO_WR_CLI2GRP_MAP0` before the visible `CID15` mask at the start of this range.
- Previous chunks likely contain earlier `MMEA2` DRAM/GMI/IO arbitration groups and earlier `MMEA2_EDC_CNT*` counterpart context for the full MMEA2 block.
- Next chunk: completes `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` and continues the `MMEA3_ADDRDEC0` column/high-column/row/decode register families.
- Companion generated headers provide register offsets and defaults. This chunk alone cannot identify the MMIO address or reset value of any field.
- Hardware value meanings and programming order are not visible here. Field names imply behavior, but legal enumerations and sequencing constraints must be taken from the ASIC spec or from downstream driver code.


### chunk_8097352c449c_0009 lines 18908-21251

# Chunk Research: chunk_8097352c449c_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 18908-21251

## Scope

This chunk is a generated-style AMD MMHUB 9.4.1 register shift/mask header segment. It does not define functions, structs, executable statements, or local variables. Its public surface is preprocessor constants used by other AMDGPU MMHUB code to compose, update, and decode 32-bit register values.

The visible register families cover:

- Tail of `MMEA3_ADDRDEC0` column/row-map selection fields.
- Complete `MMEA3_ADDRDEC1` and `MMEA3_ADDRDEC2` address decoder field definitions.
- `MMEA3` address normalization, IO client grouping, IO priority, SDP arbitration, credits, request controls, latency sampling, performance counters, EDC/DSM/error-injection, clock-gating, error-status, and address-decoder selection fields.
- Beginning of address block `mmhub_ea_mmeadec4`, including `MMEA4_DRAM_*` and `MMEA4_GMI_*` grouping, lazy accumulation, CAM, burst, and priority fields through the start of `MMEA4_GMI_WR_PRI_URGENCY`.

## APIs And Macro Surface

Every exposed item follows the local register-field naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register.

These macros are intended to be paired with register-address definitions from companion generated headers and with AMDGPU register access helpers in C code. They are not self-contained APIs; without the corresponding register offsets and register write/read helpers, they only describe bit layout.

Important API families in this chunk:

- `MMEA3_ADDRDEC0_COL_SEL_HI_*` and `MMEA3_ADDRDEC0_RM_SEL_*` expose high-column selection and row-map/channel-bit selection for chip-select groups `CS01`, `CS23`, `SECCS01`, and `SECCS23`.
- `MMEA3_ADDRDEC1_*` and `MMEA3_ADDRDEC2_*` expose a repeated address decoder schema:
  - base-address registers for primary chip selects `CS0..CS3` and secondary chip selects `SECCS0..SECCS3`;
  - address masks for `CS01`, `CS23`, `SECCS01`, and `SECCS23`;
  - address geometry configuration fields such as `NUM_BANK_GROUPS`, `NUM_RM`, `NUM_ROW_LO`, `NUM_ROW_HI`, `NUM_COL`, `NUM_BANKS`, and `HI_COL_EN`;
  - bank, row, and column bit selection fields;
  - row-map selectors `RM0..RM2`, `CHAN_BIT`, and even/odd row-MSB inversion fields.
- `MMEA3_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA3_ADDRNORMGMI_GLOBAL_CNTL` expose global hash interleave enables for 64K, 2M, and 1G modes.
- `MMEA3_IO_*` exposes IO-side client-to-group maps, read/write combine flush timers, group burst limits, per-group aging, queuing, fixed-priority, urgency, urgency masking by client ID, and quantized priority thresholds.
- `MMEA3_SDP_*` exposes arbitration and credit state for DRAM, GMI, and IO paths, including final burst limits, read-only virtual channel flags, error event/halt request bits, virtual-channel priority, tag reserves, credit reserves, and request override controls.
- `MMEA3_MISC`, `MMEA3_MISC2`, and `MMEA3_ADDRDEC_SELECT` expose cross-path policy bits for relative priority, early write return, link manager thresholds, chip-select switching/favoring, IO read/write priority enablement, return swap mode, and channel ranges assigned to DRAM/GMI address decoders.
- `MMEA3_LATENCY_SAMPLING`, `MMEA3_PERFCOUNTER_*`, and `MMEA3_PERFCOUNTER_RSLT_CNTL` expose instrumentation controls and counter value fields.
- `MMEA3_EDC_*`, `MMEA3_DSM_*`, `MMEA3_CGTT_CLK_CTRL`, `MMEA3_EDC_MODE`, and `MMEA3_ERR_STATUS` expose error-detection counters, diagnostic/error-injection controls, clock gating overrides, EDC mode bits, and clear/status bits.
- `MMEA4_DRAM_*` and `MMEA4_GMI_*` in the `mmhub_ea_mmeadec4` address block expose the same class of group-mapping and arbitration knobs for DRAM and GMI paths: 32 client-ID group maps, group-to-VC maps, lazy accumulation thresholds/timeouts, CAM depth/reorder settings, page burst limits, and priority coefficients.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order, which mirrors hardware register grouping. C code that includes this header supplies the actual control flow by reading registers, clearing masked fields, shifting new values by `__SHIFT`, applying `_MASK`, and writing the final value back.

The implied hardware configuration flow visible from the field order is:

1. Address decoder programming maps MMHUB address bits into chip selects, banks, rows, columns, row-map selectors, and channel bits.
2. Address normalization global controls define hash interleave behavior for DRAM and GMI paths.
3. IO client IDs are assigned to arbitration groups, then read/write combining, burst, priority, urgency, and quantization behavior are tuned per group.
4. SDP arbitration selects how DRAM/GMI/IO request streams share final resources, virtual channels, tags, and credit pools.
5. Instrumentation and error-handling registers configure latency sampling, performance counters, EDC/DSM behavior, clock gating, error status clearing, and decoder selection.
6. The next address block starts analogous DRAM/GMI arbitration definitions for `MMEA4`.

Because this is a preprocessor-only header, there are no branches, loops, locking paths, error returns, or memory allocations to analyze in this chunk.

## State And Hardware Semantics

The chunk models persistent MMHUB hardware register state. The state is not stored in C objects here; it exists in hardware registers addressed elsewhere.

Address decoder state:

- `BASE_ADDR_*` fields combine a one-bit `CS_EN` enable with a broad `BASE_ADDR` field occupying bits 1-31.
- `ADDR_MASK_*` fields similarly occupy bits 1-31 and define address match coverage.
- `ADDR_CFG_*` encodes memory geometry and whether high column selection is enabled.
- `ADDR_SEL*`, `COL_SEL_*`, and `RM_SEL_*` fields encode how address bits are routed into bank, row, column, channel, and row-map decisions.
- `SECCS*` variants indicate a parallel secondary chip-select mapping path that must stay consistent with primary chip-select fields.

Arbitration and quality-of-service state:

- Client-to-group maps pack 16 client IDs per register using two-bit group selectors; `MAP0` covers CIDs 0-15 and `MAP1` covers CIDs 16-31.
- Group-to-VC maps use three-bit virtual-channel selectors for four groups.
- Lazy accumulation registers expose per-group delays plus request accumulation thresholds, timeouts, and idle maximums.
- CAM controls expose group depths, reorder limits, refill chaining, and page-based chaining.
- Priority registers expose aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients, urgency modes, and quantization thresholds for read/write paths.
- Burst registers define low/high read and write limits in byte-wide fields.

Error, debug, and instrumentation state:

- EDC count registers expose small packed counters for SEC/DED/SED events across DRAM, GMI, IO, return tag memories, page memories, and MAM memories.
- DSM control registers expose diagnostic memory irritator data, single-write enables, error-injection enables, per-memory injection delay selection, and a global injection delay.
- `EDC_MODE` controls counted/propgated fatal/uncorrectable behavior and bypass.
- `ERR_STATUS` exposes read/write response status, data status/parity error, error-clear, busy-on-error, and FUE flag fields.
- Performance counter registers expose counter low/high values, compare value, per-counter event selection, modes, enable/clear bits, global result selection, trigger, clear-all, enable-any, and stop-on-saturate control.
- `CGTT_CLK_CTRL` exposes clock-gating delay, hysteresis, light-sleep override, soft stall overrides, and soft overrides for write/read/return/register paths.

## Dependencies

Visible dependencies are naming and layout dependencies rather than C includes:

- Consumers need companion register-address headers for the `MMEA3_*` and `MMEA4_*` register offsets. This `_sh_mask.h` chunk only defines bit positions and masks.
- Consumers need AMDGPU register access helpers and field-composition helpers or equivalent manual masking/shifting.
- The macros depend on a generated register database remaining internally consistent across address, shift, and mask headers. A mismatch between this file and offset/default-value headers would silently misprogram hardware.
- The same field layout appears repeated across read/write, DRAM/GMI/IO, and decoder instances, so callers likely rely on pattern symmetry when programming multiple paths.

## Risks And Edge Cases

- The chunk starts mid-register: lines 18908-18911 contain only remaining masks for `MMEA3_ADDRDEC0_COL_SEL_LO_CS23`; the corresponding comment and shifts are outside this chunk. A merged report must recover that context from the previous chunk.
- The chunk ends mid-register at `MMEA4_GMI_WR_PRI_URGENCY__GROUP0_URGENCY_MODE__SHIFT`; masks and remaining urgency-mode shifts for that register are expected after line 21251. A merged report must not treat the visible `MMEA4_GMI_WR_PRI_URGENCY` definition as complete.
- Many masks use high bits such as `0x80000000L` and `0xF0000000L`. This follows the generated style, but consumers should use unsigned-safe operations where required by local helpers to avoid signed-long surprises on architectures where `long` width/sign behavior matters.
- The packed fields are dense and adjacent. Any caller that writes a field without clearing by `_MASK` first can corrupt neighboring state.
- Address decoder fields must be programmed consistently across base address, mask, geometry, row/column/bank selection, and chip-select groups. The header cannot enforce that consistency.
- Primary and secondary chip-select variants have nearly identical field layouts. Copy/paste mistakes in consumers could program `CS*` when `SECCS*` was intended, or `CS01` when `CS23` was intended.
- EDC/DSM/error-injection controls are potentially destructive if enabled in production paths. The masks make the controls accessible but do not encode safety policy.
- `ERR_STATUS__CLEAR_ERROR_STATUS_MASK` is a control bit in a status register; read-modify-write code must account for write-one-to-clear or similar hardware semantics from external documentation/source code, because this header cannot express side effects.
- Repeated register families make generated-header drift hard to spot by review. Validation should prefer generated database checks or build-time register tests where available.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` and likely the earlier `MMEA3_ADDRDEC0` base, mask, address configuration, and low-column shift definitions.
- Next chunk context is needed to finish `MMEA4_GMI_WR_PRI_URGENCY` and continue the `mmhub_ea_mmeadec4` address block.
- The register offset definitions for all visible registers are outside this chunk, likely in a companion `*_offset.h` header.
- Any reset/default values, programming sequences, hardware errata, or caller-side validation are outside this chunk.
- The macro consumers that determine actual runtime control flow are outside this chunk, likely in AMDGPU MMHUB initialization, memory-controller configuration, performance-counter, and error-handling code.


### chunk_315e04cd3de1_0010 lines 21252-23614

# Chunk Research: chunk_315e04cd3de1_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 21252-23614

## Scope

This chunk is a generated AMD MMHUB 9.4.1 shift/mask header slice. It contains preprocessor constants for hardware register bitfields: `*_SHIFT` macros provide bit positions and `*_MASK` macros provide raw bit masks, usually with an `L` suffix. There are no C functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `MMEA4_GMI_WR_PRI_URGENCY`, covers the remainder of the visible `mmhub_mmea4` register field masks, then enters the next address block marker `mmhub_pctldec0`. It ends inside `PCTL0_MMHUB_DEEPSLEEP_IB`, after the `DS0` through `DS9` shift definitions and before that register's remaining fields or masks.

Within the range there are 2,171 `#define` lines: 1,088 shift definitions and 1,083 mask definitions. The small imbalance is caused by the arbitrary chunk boundaries at the beginning and end.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU MMHUB register access code. The visible macro pattern is:

- `MMEA4_<REGISTER>__<FIELD>__SHIFT`
- `MMEA4_<REGISTER>__<FIELD>_MASK`
- `PCTL0_<REGISTER>__<FIELD>__SHIFT`
- `PCTL0_<REGISTER>__<FIELD>_MASK`

Major groups visible in this chunk:

- Tail of `MMEA4_GMI_WR_PRI_URGENCY`, plus read/write GMI urgency masking for client IDs `CID0` through `CID31`.
- GMI read/write quantum threshold registers `PRI_QUANT_PRI1` through `PRI_QUANT_PRI3`, each packing group 0-3 threshold fields.
- Address normalization ranges `MMEA4_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, and offset registers for selected ranges. These expose range valid bits, legacy MMIO hole enable, interleave channel/die/socket/address-select fields, base/limit addresses, destination fabric ID, and high-address offset controls.
- DRAM and GMI hole controls, non-power-of-two channel configuration, global hash interleave controls, and address-decode channel selection.
- Address decode configuration: bank masks/grouping, miscellaneous masks for pseudo-channel/channel/chip-select/rank-multiply fields, DRAM and GMI hash controls for banks, pseudo-channel, chip-select, and harvest forcing.
- Repeated address decoder instances `MMEA4_ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`. Each instance defines base-address enable/address fields for primary and secondary chip selects, address masks, address geometry config, bank/row/column selectors, column high/low selectors, and row-mode selection for primary and secondary chip-select pairs.
- IO client grouping and IO arbitration controls: read/write `CLI2GRP_MAP0/1`, combine-flush timers, group burst limits, age/queue/fixed/urgency priority coefficients, urgency masks for all 32 CIDs, and quantum thresholds.
- SDP arbitration and priority controls: DRAM/GMI/final arbitration, DRAM/GMI/IO priority packing, request credits, virtual-channel tag/credit reserves, request pass/chain/domain overrides, and miscellaneous arbitration behavior such as relative priorities, early write return enables, link manager thresholds, and chip-select switching preferences.
- Latency and performance monitoring: sampler selectors for DRAM/GMI/IO/read/write/atomic/VC filters, 64-bit-style counter low/high fields, per-counter config, and result-control triggers.
- Error detection and correction: `EDC_CNT`, `EDC_CNT2`, and `EDC_CNT3` packed counters for single/double-error events across DRAM, GMI, IO, return-tag, page-memory, and MAM memories; `EDC_MODE` behavior bits; and `ERR_STATUS` fields for SDP response status, data status, parity error, clear, busy-on-error, and FUE flag.
- DSM/error-injection controls: `DSM_CNTL`, `DSM_CNTLA`, `DSM_CNTL2`, and `DSM_CNTL2A` fields for irritator data, single-write enable, error injection enable, delay selection, and shared injection delay across command/data/tag/page memories.
- Clock, miscellaneous, and address-decode selection controls: `CGTT_CLK_CTRL`, `MISC`, `MISC2`, and `ADDRDEC_SELECT`.
- Start of `mmhub_pctldec0`: `PCTL0_CTRL` power-gating/deep-sleep/idle-threshold/protection-fault/EA SDP ACK override/status fields, and the beginning of `PCTL0_MMHUB_DEEPSLEEP_IB` deep-sleep input bits.

## Control Flow

There is no local control flow. These macros are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Include this generated `*_sh_mask.h` header alongside the matching MMHUB register-address header.
2. Select a register address macro from the companion address header.
3. Use the matching `SHIFT` and `MASK` definitions to pack field values, extract readback fields, or perform read/modify/write updates through AMDGPU register helpers.
4. Program related field groups in hardware-specific sequences defined elsewhere, for example address normalization before decode selection, priority mapping before arbitration behavior, or error-injection controls only under diagnostic paths.

This header does not encode register offsets, reset values, legal enum values, access type, polling loops, write-one-to-clear semantics, or required hardware ordering.

## State And Data Effects

This chunk has no software storage and changes no software or hardware state by itself. Its constants describe stateful MMHUB hardware fields that consumers may use to configure or observe:

- GMI and IO arbitration state, including client grouping, urgency masking, age/queue/fixed priority coefficients, quantum thresholds, burst limits, and read/write priority assignment.
- Address routing state, including normalized address ranges, destination fabric IDs, memory holes, interleave modes, DRAM/GMI hash behavior, harvested bank forcing, chip-select base/mask/config, row/column/bank selection, and address decoder channel ranges.
- SDP request and credit state, including arbitration between DRAM/GMI/IO, virtual-channel credit reservations, tag limits, pass-PW overrides, chain behavior, and inner-domain mode.
- Performance and latency observation state, including sampler filters, counter configuration, start/stop triggers, and counter result fields.
- Error monitoring and injection state for MMHUB internal memories, including SEC/DED/SED counters, DSM irritator data, single-write controls, delayed error injection, EDC mode, and response error status.
- Clock-gating and power-management-adjacent state through `CGTT_CLK_CTRL`, `PCTL0_CTRL`, and the partial deep-sleep input bit definitions.

Incorrect masks or shifts would not necessarily produce compile failures. They can silently corrupt adjacent hardware fields during read/modify/write operations, which may affect memory routing, fairness/latency, error reporting, diagnostic injection, MMHUB clock gating, or power-gating state.

## Dependencies

- The direct language dependency is the C preprocessor; this file contributes globally visible macros after inclusion.
- These field macros depend on the matching MMHUB 9.4.1 address-definition header for MMIO offsets. This chunk defines only bit positions and masks.
- Consumers depend on AMDGPU register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register address macros.
- Semantic correctness depends on AMD hardware metadata for MMHUB 9.4.1. The visible names expose field intent, but not reset defaults, legal values, read/write permissions, side effects, or programming sequences.
- The `MMEA4_ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` families are generated as parallel instances with repeated field layouts. Any consuming code that parameterizes over decoder instance depends on that naming and packing symmetry.
- DRAM and GMI field families often appear as paired definitions with the same layout. Code that selects memory target type by prefix depends on those pairs remaining aligned.
- `PCTL0_*` belongs to a new `addressBlock: mmhub_pctldec0`, so consumers need the companion PCTL address definitions and any power-controller sequencing code outside this slice.

## Risks And Invariants

- The range is not self-contained. It starts after the comment and early shift definitions for `MMEA4_GMI_WR_PRI_URGENCY`, and it ends before `PCTL0_MMHUB_DEEPSLEEP_IB` masks.
- Bitfield integrity is the core invariant. Every mask must match its corresponding shift and width; many registers pack unrelated controls into one 32-bit value.
- Repeated patterns must stay consistent across read/write, DRAM/GMI/IO, and decoder-instance variants. A single out-of-family typo can break generic programming code that assumes symmetry.
- Full-width and high-bit masks such as `0x80000000L`, `0xFFFFFFFFL`, and `0xFFFFF000L` should preserve their suffix and width assumptions. Changing them can alter signedness or helper arithmetic.
- Reserved or undocumented fields are not explicitly labeled here, so consumers should preserve unknown bits unless hardware documentation says a write value is required.
- Error-injection and DSM controls are high risk. Accidentally enabling injection or single-write irritator behavior in normal paths could create artificial memory errors or misleading diagnostics.
- Address normalization and decode fields are high risk. Bad base/limit/mask/hash/interleave/chip-select programming can route memory transactions incorrectly or make portions of memory inaccessible.
- Clock-gating and PCTL fields are sequencing-sensitive. This header gives bit positions only; it does not state when power-gating, deep sleep, ACK overrides, or idle thresholds may safely be changed.
- Some names expose generated hardware terminology such as `GMI`, `SDP`, `VC`, `RRET`, `WRET`, `MAM`, `FUE`, `SED`, `DED`, and `DSM`. Their exact behavior must be resolved in hardware docs or call sites before modifying usage.

## Unresolved Cross-Chunk References

- The start of `MMEA4_GMI_WR_PRI_URGENCY`, including its comment and `GROUP0_URGENCY_*` shift definitions, is before line 21252.
- Earlier `MMEA4_GMI_*` priority/client-grouping context is outside this chunk, so this report cannot determine the full GMI arbitration configuration sequence.
- The chunk begins after the `mmhub_mmea4` address-block marker; the block start and earlier MMEA4 registers are outside this range.
- `PCTL0_MMHUB_DEEPSLEEP_IB` continues after line 23614. Its remaining shift fields, masks, and following PCTL0 registers are outside this chunk.
- The include guard, license, generator metadata, and file-level comments are outside this range.
- Matching register address macros are outside this slice, so offsets, address spaces, and access mechanisms cannot be mapped here.
- Runtime AMDGPU call sites are outside this chunk; they are needed to identify which fields are actively programmed, which are read-only status, and which are debug-only.
- Hardware documentation is outside this chunk; legal values, reset values, access permissions, side effects, and safe sequencing remain unresolved.


### chunk_85bd9629f447_0011 lines 23615-25982

# Chunk Research: chunk_85bd9629f447_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 23615-25982

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comment headings and `#define` constants. There are no functions, structs, enums, includes, runtime branches, memory accesses, or include-guard boundaries visible in this range.

The range defines 2,161 macros: 1,079 `__SHIFT` constants and 1,082 `_MASK` constants. The usual exported API pattern is `REGISTER__FIELD__SHIFT` for a field's low bit and `REGISTER__FIELD_MASK` for the corresponding bit mask. The count is imbalanced because the chunk starts inside `PCTL0_MMHUB_DEEPSLEEP_IB` and ends inside `VML2VC0_VM_INVALIDATE_ENG7_REQ`.

## APIs And Data Defined

The first block continues `PCTL0` power/state-control definitions:

- The tail of `PCTL0_MMHUB_DEEPSLEEP_IB`, including `DS10` through `DS16`, `SETCLEAR`, and all visible masks for `DS0` through `DS16`.
- `PCTL0_MMHUB_DEEPSLEEP_OVERRIDE` and `_IB` fields for deep-sleep override bits across `DS0` through `DS16`, with non-IB override also exposing `DS_ATHUB`.
- `PCTL0_PG_IGNORE_DEEPSLEEP` and `_IB` fields for power-gating ignore behavior across `DS0` through `DS16`, `DS_ATHUB` where present, and `ALLIPS`.
- Per-slice `PCTL0_SLICE0` through `PCTL0_SLICE4` `CFG_DAGB_BUSY`, `CFG_DS_ALLOW`, and `CFG_DS_ALLOW_IB` fields. The busy registers expose a full-width `DB_LNCFG` field, while allow registers expose dense per-DS bitfields.
- `PCTL0_UTCL2_MISC` and `PCTL0_SLICE0` through `PCTL0_SLICE4_MISC` fields for critical register locking, tile idle thresholds, register-engine memory light sleep, PGFSM command-done forcing, register-engine-on-update behavior, read timer enable, and per-slice `DEEPSLEEP_DISCSDP`.
- `PCTL0_UTCL2_RENG_EXECUTE` and `PCTL0_SLICE0` through `PCTL0_SLICE4_RENG_EXECUTE` register-engine control fields, including execute-now, mode, start pointer, and end pointer. UTCL2 has wider pointer masks than the slices.
- `PCTL0_*_RENG_RAM_INDEX` and `PCTL0_*_RENG_RAM_DATA` for UTCL2 and slices 0-4. UTCL2 index is 11 bits; per-slice index is 10 bits; data is full 32 bits.
- `PCTL0_*_STCTRL_REGISTER_SAVE_RANGE0` through `RANGE4` and `EXCL_SET0/1` for UTCL2 and slices 0-4. Ranges use 16-bit base and limit halves; exclusion sets use two 16-bit exclusion fields.

The next address blocks cover MMHUB L1 TLB status and performance counters:

- `mmhub_l1tlb_vml1dec`: `VML1_0_MC_VM_MX_L1_TLB0_STATUS` through `TLB7_STATUS`, each exposing a 16-bit `BUSY` field.
- `mmhub_l1tlb_vml1pldec`: `VML1PL0_MC_VM_MX_L1_PERFCOUNTER0_CFG` through `PERFCOUNTER3_CFG`, each defining `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; `VML1PL0_MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL` selects counters and start/stop triggers, with `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- `mmhub_l1tlb_vml1prdec`: `VML1PR0_MC_VM_MX_L1_PERFCOUNTER_LO` and `_HI`, exposing the low 32 bits, high 16 bits, and a high-half compare value.

The `mmhub_utcl2_atcl2dec` block defines ATC L2 translation/cache control state:

- `ATCL2_0_ATC_L2_CNTL`, `CNTL2`, `CNTL3`, and `CNTL4` fields for translation request limits, cache invalidate mode, default-page routing, bank selection, cache update mode, VMID mode, big-page fragment sizing, ATS credits, invalidation delay, and multimedia IFIFO transaction limits.
- `ATCL2_0_ATC_L2_CACHE_DATA0/1/2` fields for cache entry valid state, cached attributes, virtual page address pieces, and physical page address.
- `ATCL2_0_ATC_L2_STATUS`, `STATUS2`, and `STATUS3` fields for busy state and parity error information.
- Clock and memory power controls in `ATCL2_0_ATC_L2_MISC_CG`, `MEM_POWER_LS`, and `CGTT_CLK_CTRL`.
- 4K and 2M DSM index/control fields for error injection, single writes, SEC/DED counts, and force-uncorrectable testing.
- `ATCL2_0_ATC_L2_MM_GROUP_RT_CLASSES`, a full-width group real-time class map.

The `mmhub_utcl2_vml2pfdec` block defines L2 page-fault, cache, identity, and parity metadata:

- `VML2PF0_VM_L2_CNTL`, `CNTL2`, `CNTL3`, and `CNTL4` for enabling L2 cache/fragment processing, endian swap modes, PDE/PTE cache modes, invalidate controls, bank selection, effective sizes, force-miss controls, partition count, physical TAP request controls, multimedia IFIFO limits, and clock-gating override.
- `VML2PF0_VM_L2_STATUS` busy and parity-error indicators.
- Dummy page fault control and dummy page address registers.
- Protection fault controls `VML2PF0_VM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, and `MM_CNTL4`, including status clearing, default fault-enable behavior, retry/no-retry interrupt routing, active page migration, and VML1 read/write client no-retry masks.
- Protection fault status and address registers exposing more-faults, walker error, permissions, mapping error, client ID, read/write, atomic, VMID, VF/VFID, logical fault address, and default physical fault address fields.
- Context1 identity aperture low/high logical addresses and shared identity physical offset fields.
- `VML2PF0_VM_L2_MM_GROUP_RT_CLASSES`, a dense 32-bit per-group real-time class map.
- Reserved client-ID bank selection controls, parity checking/forced mismatch controls, and L2 clock-gating timing/override fields.

The final visible block starts `mmhub_utcl2_vml2vcdec` virtual context and invalidation definitions:

- `VML2VC0_VM_CONTEXT0_CNTL` through `VML2VC0_VM_CONTEXT15_CNTL`. Each context uses the same layout: context enable, page-table depth, page-table block size, retry controls, and interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `VML2VC0_VM_CONTEXTS_DISABLE`, with one disable bit per context 0-15.
- `VML2VC0_VM_INVALIDATE_ENG0_SEM` through `ENG17_SEM`, each exposing a one-bit semaphore.
- `VML2VC0_VM_INVALIDATE_ENG0_REQ` through the beginning of `ENG7_REQ`. Each complete visible invalidate request exposes per-VMID invalidate bits, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidate selectors, L1 PTE invalidate, and protection-fault-status-address clear. `ENG7_REQ` is only partially visible.

These macros are the API surface. Users can reference them directly or through token-pasting register helpers, so exact register names, field names, numeric shifts, and masks are all externally significant.

## Control Flow

There is no runtime control flow in this chunk. It does not call functions, branch, loop, or mutate C state.

The indirect control flow is in consumers:

1. MMHUB 9.4 code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_default.h`, and `mmhub_9_4_1_sh_mask.h`.
2. AMDGPU helper macros such as `REG_SET_FIELD`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET` combine register offsets/defaults with these shift/mask definitions.
3. Driver code programs or decodes MMIO register values for L2 cache setup, VM context setup, TLB/cache invalidation, fault handling, clock gating, and power-management behavior.

The visible hardware behavior is implemented outside this header, primarily in MMHUB driver code and in the GPU hardware blocks described by the field names.

## State And Data Effects

The chunk has no mutable software state. Its state effect is contractual: it defines how 32-bit MMHUB register values are packed for this ASIC generation.

The represented hardware state includes:

- PCTL0 deep-sleep allow, override, ignore, slice busy, register-engine, and state-save controls.
- L1 TLB busy status and performance counter configuration/result selection.
- ATCL2 translation request limits, cache content readout fields, cache invalidation behavior, parity status, DSM error injection controls, and clock/memory power settings.
- VML2PF L2 cache configuration, invalidate controls, page fault policy, identity aperture mapping, protected fault status/address capture, reserved-client bank routing, parity checking, and clock-gating overrides.
- VML2VC virtual memory context enable/fault policy bits, context disable state, invalidation semaphores, and invalidate request command fields.

Incorrect constants would not corrupt local C memory by themselves, but downstream code could program or interpret the wrong hardware bits. In this chunk that can affect GPU virtual memory setup, TLB/cache invalidation, page fault handling, interrupt routing, parity/error injection behavior, clock gating, or deep-sleep entry permissions.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes this header and uses visible `VML2PF0_VM_L2_*` and `VML2VC0_VM_CONTEXT0_CNTL` fields through `REG_SET_FIELD` and SOC15 MMIO helpers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies matching `mm...` register offset and base-index macros. This chunk only supplies bit layouts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies matching reset/default values for many registers in this range, including PCTL0, ATCL2, VML2PF, and VML2VC registers.
- SOC15/AMDGPU register helper macros are required for normal consumers that token-paste `REGISTER` and `FIELD` into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Sibling MMHUB generated headers for nearby generations contain similar register families, but generation-specific differences are meaningful. For example, comparable PCTL0 deep-sleep fields exist in MMHUB 1.7 and 1.8.0 headers, but this report covers only the MMHUB 9.4.1 field map.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently alter unrelated hardware fields.
- Macro spelling is an ABI-like source contract for token-pasting helpers. Renaming a field can break consumers even if the numeric value is unchanged.
- Offsets/defaults must be paired with the same ASIC generation. These field macros do not define absolute register addresses and should not be mixed with another generation's offset header.
- Repeated families must remain internally aligned. PCTL0 slice 0-4, VML2VC context 0-15, and invalidation engine 0-17 layouts intentionally repeat; a drift in one instance can compile while changing one slice, context, or engine only.
- Dense bitmaps are fragile. `DS0`-`DS16`, context disable bits, group RT class bits, and per-VMID invalidate bits depend on exact bit positions.
- Fault and invalidate controls are high-impact fields. Wrong masks for retry/no-retry fault policy, fault status clearing, L1/L2 invalidate selection, or flush type can cause stale translations, missing interrupts, or misleading fault diagnostics.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must avoid applying additional shifts or signed interpretations that narrow these hardware values.
- The file appears generated from register data. Manual edits should be treated as high risk unless checked against the authoritative register database or hardware documentation.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `PCTL0_MMHUB_DEEPSLEEP_IB`, including the register heading and `DS0` through `DS9` shift constants. This chunk starts at `DS10__SHIFT` but includes all `PCTL0_MMHUB_DEEPSLEEP_IB` masks.
- The surrounding PCTL0 address block begins before this range. Earlier PCTL0 control, status, and deep-sleep definitions are required for a complete PCTL0 summary.
- The chunk introduces address block comments for `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, `mmhub_l1tlb_vml1prdec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, and `mmhub_utcl2_vml2vcdec`, but later registers in `mmhub_utcl2_vml2vcdec` continue beyond this range.
- Lines after this chunk complete `VML2VC0_VM_INVALIDATE_ENG7_REQ` masks and continue with invalidate request definitions for engines 8 and higher. Only the first `ENG7_REQ` mask is visible here.
- The matching register addresses, reset defaults, hardware programming sequences, and interrupt/fault handling code are outside this chunk.


### chunk_9f549dbd0903_0012 lines 25983-28455

# Chunk Research: chunk_9f549dbd0903_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 25983-28455

## Scope

This chunk is a middle slice of the generated MMHUB 9.4.1 register mask/shift header. It contains preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,107 `#define` entries: 1,051 `__SHIFT` constants and 1,056 `_MASK` constants. The imbalance is expected because the chunk starts inside the mask half of `VML2VC0_VM_INVALIDATE_ENG7_REQ` and ends inside the shift half of `DAGB5_WR_ADDR_DAGB_MAX_BURST1`.

## APIs And Data Defined

The exported API is the generated macro naming contract consumed by AMDGPU register helpers: `REGISTER__FIELD__SHIFT` gives a field low-bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers pair these names with register address macros from the companion `mmhub_9_4_1_offset.h` header and, where useful, reset/default values from `mmhub_9_4_1_default.h`.

Visible MMHUB virtual-memory and invalidation definitions include:

- Tail masks for `VML2VC0_VM_INVALIDATE_ENG7_REQ`, then complete request bitfields for invalidation engines 8-17. Each complete request block exposes `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidate bits, L1 PTE invalidate, and protection-fault-status clear.
- Acknowledgement fields for invalidation engines 0-17, with `ACK` and `CLEAR_FAULT_STATUS_ADDR_ACK` shift/mask pairs.
- Address range low/high registers for invalidation engines 0-17. Low words expose `LOGICAL_ADDR_LO32` and `ENABLE` fields; high words expose `LOGICAL_ADDR_HI32`.
- VM context page-table base, start, and end address low/high fields for contexts 0-15.

Visible shared VM aperture, virtualization, and interconnect definitions include:

- `mmhub_utcl2_vmsharedpfdec` fields for PF-side MMIO base/limit, PCI control/arbitration, top-of-DRAM and DRAM2 limit registers, frame-buffer offset, system aperture default address LSB/MSB, steering, shared virtual reset request, memory-power light sleep, cacheable DRAM start/end/control, APT control, local HBM start/end/lock control, and XGMI local-frame-buffer control/size.
- Generic `MC_VM_XGMI_LFB_CNTL` and `MC_VM_XGMI_LFB_SIZE` aliases in the same PF area.
- `mmhub_utcl2_vmsharedvcdec` fields for frame-buffer base/top, AGP top/bottom/base, system aperture low/high, and `VMSHAREDVC0_MC_VM_MX_L1_TLB_CNTL` fields such as L1 enable, system access mode, advanced driver model, MTYPE, ATS, ATC, retry, and invalidation behavior.
- `mmhub_utcl2_vmsharedhvdec` fields for per-VF frame-buffer size/offset registers VF0-VF15, IOMMU controls, MARC base/reloc/length registers, PCIE ATS control for PF and VF0-VF15, UTCL2 clock-gating control, active function ID, and `VMSHAREDHV0_MC_VM_XGMI_GPUIOV_ENABLE` enable bits for VF0-VF15 plus PF.

Visible performance-counter definitions include:

- `ATCL2PFCNTR0_ATC_L2_PERFCOUNTER_LO/HI` result fields and `ATCL2PFCNTL0_ATC_L2_PERFCOUNTER0_CFG`, `...1_CFG`, and result-control fields for ATC L2 counters.
- `VML2PL0_MC_VM_L2_PERFCOUNTER0_CFG` through `...7_CFG` and `VML2PL0_MC_VM_L2_PERFCOUNTER_RSLT_CNTL` selector/control fields.
- `VML2PR0_MC_VM_L2_PERFCOUNTER_LO/HI` result fields.

Visible DAGB5 request/credit and bandwidth definitions include:

- `DAGB5_RDCLI0` through `DAGB5_RDCLI15` and `DAGB5_WRCLI0` through `DAGB5_WRCLI15`. Each client block defines virtual channel, TLB-credit check, urgent high/low thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD.
- Read-side and write-side global controls: `DAGB5_RD_CNTL`, `DAGB5_WR_CNTL`, `DAGB5_RD_GMI_CNTL`, `DAGB5_WR_GMI_CNTL`, `DAGB5_RD_ADDR_DAGB`, and `DAGB5_WR_ADDR_DAGB`.
- Per-VC output max-burst and lazy-timer fields for DAGB5 read/write paths.
- Clock-gating and light-sleep override fields for DAGB5 read/write, L1TLB read/write, and ATCVM read/write clock-control registers.
- Read address-DAGB max-burst/lazy-timer client fields for clients 0-15, read VC0-VC7 controls, read miscellaneous control, read TLB credit, and read pending-summary registers for ASK, GO, global-send, TLB, OARB, and OSD.
- Write address-DAGB max-burst/lazy-timer client fields for clients 0-7 and the first two `DAGB5_WR_ADDR_DAGB_MAX_BURST1` shift entries for clients 8 and 9 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. All definitions are compile-time constants.

The implied downstream flow is:

1. `amdgpu/mmhub_v9_4.c` includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and `mmhub_9_4_1_default.h`.
2. MMHUB setup code uses SOC15 register access helpers and field helpers such as `REG_SET_FIELD`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET`.
3. Register address macros select the MMIO register, while these mask/shift macros pack or unpack field values.
4. Hardware-visible state changes only in the external C code that reads or writes MMIO registers; this header does not sequence those operations itself.

Within this slice, the conceptual programming flows supported by the macros are VM invalidation, VM context page-table programming, aperture setup, SR-IOV/PF/VF address-window programming, ATS/IOMMU control, MMHUB and ATC/VML2 performance-counter selection/readout, and DAGB5 arbitration/bandwidth/credit/clock-gating setup.

## State And Data Effects

The chunk has no mutable C state and performs no direct reads or writes. Its constants describe mutable hardware state in MMHUB 9.4.1:

- VM invalidation request and acknowledgement fields affect TLB/page-walk cache invalidation and protection-fault-status clearing for per-engine invalidation paths.
- VM context base/start/end address fields represent page-table roots and virtual address apertures for contexts 0-15.
- Shared PF/VC/HV aperture fields represent frame-buffer, AGP, system aperture, local HBM, DRAM, XGMI LFB, IOMMU, ATS, and SR-IOV VF mapping state.
- Perf-counter fields represent selection, mode, result control, and low/high counter data for ATC L2 and VM L2 monitoring.
- DAGB5 fields represent request routing, bandwidth throttling, urgent thresholds, outstanding request limits, virtual-channel behavior, TLB credit policy, pending status, and clock-gating or light-sleep overrides.

Incorrect constants here do not corrupt memory inside the header, but they can cause external driver code to set, clear, preserve, or decode the wrong hardware bits.

## Dependencies

- Direct C consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes the MMHUB 9.4.1 offset, mask/shift, and default headers together.
- Companion address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mm...` register address constants and base-index information. This chunk does not define addresses.
- Companion reset/default dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many visible registers, including invalidation request, shared VM, XGMI, and DAGB5 registers.
- Helper dependency: common AMDGPU/SOC15 register helpers expect exact generated names so token-pasting or field-helper calls can resolve `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware-generation dependency: similar DAGB and MMHUB register families exist in other generated headers such as `mmhub_1_7_sh_mask.h`, but MMHUB 9.4.1 values are ASIC-specific and should not be treated as interchangeable.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently program an adjacent hardware field while compiling successfully.
- Macro spelling is part of the API. Renaming a register or field macro can break token-pasting consumers even if the numeric value is unchanged.
- Shift/mask pairs must remain aligned. The repeated VM context, invalidation engine, VF, perf-counter, DAGB client, VC, and client-burst/lazy-timer blocks are especially vulnerable to copy/paste drift across instance numbers.
- Full-width masks such as address payload fields and several low/high register halves require consumers to apply any required address shifting or range validation externally.
- Status and acknowledgement fields are sensitive: wrong masks for invalidate acknowledgements or pending summaries can make polling code miss completion, clear the wrong state, or misdiagnose a hang.
- SR-IOV and XGMI fields are security- and isolation-sensitive because PF/VF enable, aperture, ATS, IOMMU, and local-frame-buffer definitions affect what virtual functions can address.
- DAGB bandwidth, credit, and OSD fields affect arbitration and forward progress. Bad constants can produce performance regressions, starvation, over-throttling, or too many outstanding transactions.
- The file is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, the matching offset/default headers, and equivalent generated families in other ASIC versions.

## Unresolved Cross-Chunk References

- Lines before 25983 contain the `VML2VC0_VM_INVALIDATE_ENG7_REQ` heading, all shift entries, and the `PER_VMID_INVALIDATE_REQ_MASK`; this chunk starts with the remaining `ENG7_REQ` masks.
- Lines after 28455 complete `DAGB5_WR_ADDR_DAGB_MAX_BURST1` with client 10-15 shifts and all client 8-15 masks, then continue into later DAGB5 write-side definitions.
- The full file include guard, earlier MMHUB 9.4.1 register families, later register families, and closing `#endif` are outside this range.
- Absolute MMIO addresses and base-index values for the visible register names must be resolved from `mmhub_9_4_1_offset.h`.
- Legal enumerated values and programming order for flush types, MTYPE, ATS/IOMMU controls, perf-counter selectors, virtual channels, bandwidth windows, and clock-gating modes are not defined in this chunk.
- Runtime sequencing, locking, polling, and error handling for VM invalidation, aperture setup, performance counters, and DAGB configuration live in AMDGPU C sources rather than this generated header slice.


### chunk_29bd9c26886c_0013 lines 28456-30835

# Chunk Research: chunk_29bd9c26886c_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 28456-30835

## Scope

This chunk is a generated AMD MMHUB ASIC register shift/mask header segment. It exports C preprocessor constants for bit positions and masks only; there are no functions, types, runtime branches, or storage definitions. The visible area covers the tail of the `DAGB5` write-side register field definitions, the complete `addressBlock: mmhub_dagb_dagbdec6` field-map section, and the beginning of `addressBlock: mmhub_dagb_dagbdec7`.

## API Surface

The exported API is a large set of `#define` names following:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers can use these constants with MMIO register addresses from companion `*_d.h`/offset headers or register accessor helpers elsewhere in the AMDGPU driver. This chunk does not define register addresses, enum values, accessor functions, or symbolic field encoders.

Visible register families include:

- `DAGB5_WR_ADDR_DAGB_MAX_BURST1` tail fields for clients 10-15, continuing a register started before this chunk.
- `DAGB5_WR_ADDR_DAGB_LAZY_TIMER1`, `DAGB5_WR_DATA_DAGB`, `DAGB5_WR_DATA_DAGB_MAX_BURST0/1`, and `DAGB5_WR_DATA_DAGB_LAZY_TIMER0/1`.
- `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL` virtual-channel credit and bandwidth fields.
- `DAGB5_WR_CNTL_MISC`, `DAGB5_WR_TLB_CREDIT`, `DAGB5_WR_DATA_CREDIT`, `DAGB5_WR_MISC_CREDIT`, write-client pending status registers, DBUS pending status, GPU snoop override registers, delay/misc control, FIFO/credit fullness status, performance counter registers, and reserve registers.
- Full `DAGB6` read-side and write-side maps: `RDCLI0-15`, `WRCLI0-15`, `RD_CNTL`, `WR_CNTL`, `RD_GMI_CNTL`, `WR_GMI_CNTL`, address/data DAGB controls, output max-burst/lazy-timer tables, CGTT clock controls for RD/WR, L1TLB, and ATCVM paths, VC0-VC7 controls, credit controls, pending status, snoop override, perf counters, and reserve registers.
- Start of `DAGB7_RDCLI0-10`; `DAGB7_RDCLI10` is incomplete in this chunk and continues in the next chunk.

## Field Patterns

Repeated read/write client registers (`DAGB6_RDCLI*`, `DAGB6_WRCLI*`, and visible `DAGB7_RDCLI*`) expose the same field layout:

- `VIRT_CHAN` at bits 0-2.
- `CHECK_TLB_CREDIT` at bit 3.
- `URG_HIGH` at bits 4-7.
- `URG_LOW` at bits 8-11.
- `MAX_BW_ENABLE` at bit 12 and `MAX_BW` at bits 13-20.
- `MIN_BW_ENABLE` at bit 21 and `MIN_BW` at bits 22-24.
- `OSD_LIMITER_ENABLE` at bit 25 and `MAX_OSD` at bits 26-31.

Repeated VC control registers (`*_RD_VC[0-7]_CNTL`, `*_WR_VC[0-7]_CNTL`, and `DAGB5_WR_VC[0-7]_CNTL`) expose:

- `STOR_CREDIT` bits 0-4.
- `EA_CREDIT` bits 5-10.
- `MAX_BW_ENABLE` bit 11 and `MAX_BW` bits 12-19.
- `MIN_BW_ENABLE` bit 20 and `MIN_BW` bits 21-23.
- `OSD_LIMITER_ENABLE` bit 24 and `MAX_OSD` bits 25-31.

Repeated per-client max-burst and lazy-timer tables pack eight 4-bit fields into a 32-bit register. `*_MAX_BURST0`/`*_LAZY_TIMER0` cover clients 0-7, while `*_MAX_BURST1`/`*_LAZY_TIMER1` cover clients 8-15. Repeated output tables pack `VC0-VC7` into the same eight-nibble layout.

Clock-gating/timing controls for `DAGB6_RD_CGTT_CLK_CTRL`, `DAGB6_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB6_ATCVM_RD_CGTT_CLK_CTRL`, and write-side equivalents use the same field map: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and the `LS_OVERRIDE*` bits in the upper nibble.

## Control Flow

There is no executable control flow. The only ordering is declaration order, which mirrors hardware register-block order:

1. Finish `DAGB5` write-side fields from the previous chunk.
2. Emit full `DAGB6` read client, read DAGB, read VC, and read status/control definitions.
3. Emit full `DAGB6` write client, write DAGB, write data/VC, and write status/control definitions.
4. Emit full `DAGB6` misc, FIFO, perf counter, and reserve definitions.
5. Begin `DAGB7` read-client definitions.

Driver control flow using these constants is external to this header. Typical consumers will compose register values by masking and shifting, or decode readback values for status/performance diagnostics.

## State Model

The macros describe hardware register state but hold no software state themselves.

Important state categories visible in this chunk:

- Arbitration and bandwidth state: per-client `VIRT_CHAN`, urgency, max/min bandwidth, OSD limiter, VC remap, bandwidth windows, and shared-VC count.
- Credit state: storage/EA pool credits, TLB credits, data credits, atomic credits, OSD credits, and read-return FIFO credits.
- Pipeline status: `*_PENDING` registers expose 32-bit `BUSY` bitmaps for client stages such as ASK, GO, GBLSEND, TLB, OARB, OSD, and DBUS.
- Clock/power behavior: CGTT clock-control fields and `CNTL_MISC2` disable flags affect clock gating, busy reporting, urgent boost/halt, swap control, and read-return FIFO perf/dlock settings.
- Diagnostics: FIFO empty/full fields, write/read credit-full masks, `PERFCOUNTER_LO/HI`, three perf counter config registers, and result-control trigger/clear/saturation fields.
- Reserved state: `DAGB5_RESERVE0-13` and `DAGB6_RESERVE0-13` reserve full 32-bit fields; writes should be treated as hardware-version-sensitive.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Companion register offset/address definitions must provide the actual MMIO register addresses for these field names.
- AMDGPU MMHUB initialization, clock-gating, performance-monitoring, debug, and register access code is expected to consume these masks and shifts.
- The field naming must remain synchronized with the underlying ASIC register specification for MMHUB 9.4.1.
- The chunk is structurally dependent on adjacent chunks because several register families are split by line-range boundaries.

## Risks

- Boundary truncation risk: `DAGB5_WR_ADDR_DAGB_MAX_BURST1` starts before this chunk, so this chunk lacks the comment and client 8-9 shifts. `DAGB7_RDCLI10` starts at the end and only has two shift defines here.
- Generated-header consistency risk: a wrong mask or shift silently corrupts MMIO programming. The repeated layouts make copy/paste or generator bugs hard to detect by visual inspection.
- Register-width risk: masks use 32-bit-style `...L` constants, including high-bit masks such as `0xFC000000L` and `0x80000000L`; consumers must avoid signed-width assumptions when combining or comparing values.
- Reserved-register risk: reserve masks expose full-width writable-looking constants, but hardware may require preserving reset values or avoiding writes.
- Semantic coupling risk: field names such as `DISABLE_*_CG`, `SOFT_STALL_OVERRIDE`, `LS_OVERRIDE*`, `URG_HALT_ENABLE`, and snoop override bits can affect power, clocking, coherency, or progress if programmed incorrectly.
- Repetition risk: `DAGB6` read/write blocks are nearly symmetric, but not interchangeable. Callers must use read-side macros with read-side registers and write-side macros with write-side registers.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_9f549dbd0903_0012` should contain the start of `DAGB5_WR_ADDR_DAGB_MAX_BURST1` and earlier `DAGB5` read/write context.
- Next chunk `chunk_c4baf2ff3004_0014` should contain the rest of `DAGB7_RDCLI10`, subsequent `DAGB7_RDCLI*` entries, and the rest of the `mmhub_dagb_dagbdec7` block.
- The actual register addresses are outside this chunk and likely in the matching `mmhub_9_4_1_d.h` or equivalent generated offset header.
- Runtime code that programs these fields is outside this header, so safe values, reset defaults, and sequencing requirements cannot be established from this chunk alone.


### chunk_c4baf2ff3004_0014 lines 30836-33187

# Chunk Research: chunk_c4baf2ff3004_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 30836-33187

## Scope

This chunk is part of a generated AMD MMHUB 9.4.1 shift/mask header. It exports C preprocessor constants for hardware register fields, using the generated patterns `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, variables, branches, or runtime algorithms in this range; the API is the macro namespace consumed by AMDGPU register programming code.

The chunk starts inside the `DAGB7_RDCLI10` definition: the first visible fields are `URG_HIGH` through `MAX_OSD`, and the earlier `VIRT_CHAN` and `CHECK_TLB_CREDIT` shift definitions are in the previous chunk. It ends inside `MMEA5_GMI_WR_PRI_QUANT_PRI1`, after `GROUP0/1/2_THRESHOLD__SHIFT`; the remaining shift and mask macros for that register continue after the requested range.

## APIs And Register Families

The first large section covers `mmhub_dagb_dagbdec7` register fields for DAGB instance 7:

- Read client controls: the tail of `DAGB7_RDCLI10`, complete `DAGB7_RDCLI11` through `DAGB7_RDCLI15`, `DAGB7_RD_CNTL`, `DAGB7_RD_GMI_CNTL`, `DAGB7_RD_ADDR_DAGB`, output DAGB max-burst/lazy-timer maps, read clock-gating controls, read address DAGB client maps, `DAGB7_RD_VC0_CNTL` through `DAGB7_RD_VC7_CNTL`, read miscellaneous credit controls, read TLB credits, and read pending-status bitmaps.
- Write client controls: `DAGB7_WRCLI0` through `DAGB7_WRCLI15`, `DAGB7_WR_CNTL`, `DAGB7_WR_GMI_CNTL`, `DAGB7_WR_ADDR_DAGB`, output DAGB maps, write clock-gating controls, write address/data DAGB maps, `DAGB7_WR_VC0_CNTL` through `DAGB7_WR_VC7_CNTL`, write miscellaneous credit controls, TLB/data/misc credits, write pending-status bitmaps, DBUS pending bitmaps, and GPU snoop override masks.
- DAGB-wide state: `DAGB7_DAGB_DLY`, `DAGB7_CNTL_MISC`, `DAGB7_CNTL_MISC2`, FIFO empty/full status, read/write credit-full status, performance counter low/high data, three performance counter config registers, performance result control, and `DAGB7_RESERVE0` through `DAGB7_RESERVE13`.

The second section starts the `mmhub_ea_mmeadec5` address block at line 32303 and covers MMEA5 DRAM/GMI arbitration fields:

- DRAM client-to-group maps: `MMEA5_DRAM_RD_CLI2GRP_MAP0/1` and `MMEA5_DRAM_WR_CLI2GRP_MAP0/1`, each packing 16 two-bit client group fields across the two registers.
- DRAM group-to-VC and latency behavior: `MMEA5_DRAM_RD_GRP2VC_MAP`, `MMEA5_DRAM_WR_GRP2VC_MAP`, `MMEA5_DRAM_RD_LAZY`, `MMEA5_DRAM_WR_LAZY`, read/write CAM controls, page burst, age priority, queuing priority, fixed priority, urgency priority, and quantized priority threshold registers.
- GMI equivalents: `MMEA5_GMI_RD_CLI2GRP_MAP0/1`, `MMEA5_GMI_WR_CLI2GRP_MAP0/1`, GMI group-to-VC maps, lazy controls, CAM controls, page burst, age/queuing/fixed/urgency controls, 32-bit per-CID urgency masking for read and write, and read quantized priority thresholds through the visible start of write quantized priority 1.

Most fields are packed into 32-bit registers with small masks: two-bit client group mappings, three-bit group-to-VC mappings, four-bit VC/client burst and lazy fields, five- or six-bit credit fields, one-bit enables/status flags, and full-width status masks such as `0xFFFFFFFFL`.

## Control Flow

There is no executable control flow. The effective external flow is:

1. Driver code includes this generated mask header with the paired `mmhub_9_4_1_offset.h` register-address header.
2. Code constructs or decodes 32-bit register values by shifting field values by the `__SHIFT` macro and constraining them with the paired `_MASK` macro.
3. Register access helpers write or read the actual MMIO offsets named `mmDAGB7_*` or `mmMMEA5_*`.

All sequencing requirements, such as when to change DAGB arbitration, when clock-gating overrides are legal, or how to sample performance counters, are external to this header.

## State Modeled

No C state is stored here. The macros describe hardware state for:

- DAGB7 read/write client routing to virtual channels, TLB-credit checking, urgency thresholds, bandwidth min/max controls, OSD limiting, and max outstanding settings.
- DAGB7 VC-level storage/EA credits, max/min bandwidth limits, OSD limits, TLB credits, pool credits, DBUS/data credits, FIFO/credit status, and pending request bitmaps.
- DAGB7 clock-gating/tile-level controls through `*_CGTT_CLK_CTRL`, including on-delay, off-hysteresis, soft-stall override, and low-power-state override bits.
- DAGB7 performance counter configuration and readback.
- MMEA5 DRAM and GMI arbitration: client-to-group assignment, group-to-VC mapping, lazy timing, CAM behavior, page burst, aging, fixed/queued/urgency priority, quantized priority thresholds, and per-CID urgency masking.

The companion default header gives reset defaults for the same names, for example `mmDAGB7_RDCLI10_DEFAULT`, `mmDAGB7_WRCLI0_DEFAULT`, `mmDAGB7_PERFCOUNTER*_DEFAULT`, `mmMMEA5_DRAM_*_DEFAULT`, and `mmMMEA5_GMI_*_DEFAULT`, but those defaults are not defined in this chunk.

## Dependencies

Primary dependencies are the surrounding generated MMHUB register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` provides offsets and base indices such as `mmDAGB7_RDCLI10` at `0x310a`, `mmDAGB7_WRCLI0` at `0x312c`, `mmDAGB7_PERFCOUNTER_LO/HI` and `mmDAGB7_PERFCOUNTER*_CFG`, `mmMMEA5_DRAM_RD_CLI2GRP_MAP0`, and `mmMMEA5_GMI_WR_PRI_QUANT_PRI1`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` provides reset/default values for the same `mmDAGB7_*` and `mmMMEA5_*` registers.
- AMDGPU register helper macros such as the SOC15 register-field helpers rely on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Neighboring chunks of this same file provide the incomplete beginning and end of the boundary registers, plus earlier DAGB7 read-client fields and later MMEA5 address-normalization/arbitration fields.

## Risks

- These constants are hardware ABI. A wrong shift or mask can silently program the wrong MMHUB bit, affecting memory routing, arbitration fairness, credit accounting, clock gating, cache/TLB-related flow control, or performance counter interpretation.
- The chunk boundaries split two registers. Isolated review cannot validate full `DAGB7_RDCLI10` or full `MMEA5_GMI_WR_PRI_QUANT_PRI1` definitions.
- Repeated families differ only by instance, direction, client index, VC index, or DRAM/GMI prefix. Mechanical edits can easily cross-wire read/write, DRAM/GMI, address/data, or VC/client fields while still compiling.
- Packed fields require callers to preserve unrelated bits during read-modify-write operations. This header supplies masks but does not enforce RMW safety.
- Full-width status masks such as pending, FIFO, reserve, and performance counter fields must be treated as 32-bit register values; signed-width or host-width assumptions in consumers would be a caller-side bug.
- Clock-gating override and soft-stall bits can affect power and liveness if used outside the expected hardware sequencing.
- Priority, urgency, and credit defaults visible in the default header imply tuned hardware policy. Arbitrary changes in consumers can cause starvation, throughput loss, or latency regressions.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `DAGB7_RDCLI10`, especially `VIRT_CHAN__SHIFT` and `CHECK_TLB_CREDIT__SHIFT`, and for earlier `DAGB7_RDCLI0` through `DAGB7_RDCLI9`.
- Previous context: likely contains the `mmhub_dagb_dagbdec7` address block marker and the beginning of the DAGB7 register group.
- Next chunk: needed to complete `MMEA5_GMI_WR_PRI_QUANT_PRI1` with `GROUP3_THRESHOLD__SHIFT` and all four threshold masks, then continue `MMEA5_GMI_WR_PRI_QUANT_PRI2/3` and later MMEA5 registers.
- Runtime semantics for valid field values, update ordering, side effects, and hardware reset behavior are not present in this shift/mask header; they must be resolved from the hardware spec, generated metadata, companion offset/default headers, and AMDGPU MMHUB programming code.


### chunk_6bce65eead53_0015 lines 33188-35553

# Chunk Research: chunk_6bce65eead53_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 33188-35553

## Scope

This chunk is a generated-style MMHUB 9.4.1 shift/mask header slice. It exposes C preprocessor constants for hardware register fields in the `MMEA5` address-decode/arbiter block and the beginning of the `MMEA6` block. Consumers combine these macros with the matching offset header to build MMIO register accesses, error-counter extraction tables, and field updates.

The range is data-only preprocessor content: 2,171 `#define` entries, covering 1,086 `__SHIFT` constants, 1,085 `_MASK` constants, and 193 visible register macro groups. There are no functions, structs, enums, branches, loops, runtime allocations, or direct register reads/writes in this slice.

The chunk begins mid-register with the last two masks for `MMEA5_GMI_WR_PRI_QUANT_PRI1`, then covers complete `MMEA5` address normalization, address decode, IO arbitration, SDP arbitration, miscellaneous, latency/perf, EDC/RAS, DSM/error-injection, clock-control, error-status, and selector groups. It then crosses the generated address-block boundary comment `addressBlock: mmhub_ea_mmeadec6` and covers the first `MMEA6` DRAM arbitration groups through the first three shift fields of `MMEA6_DRAM_PAGE_BURST`.

## APIs And Data Defined

The public API is a flat macro namespace:

- `REGISTER__FIELD__SHIFT` gives the field low-bit position.
- `REGISTER__FIELD_MASK` gives the field bit mask, normally as an `L`-suffixed hexadecimal literal.

Major field families in this chunk:

- `MMEA5_GMI_WR_PRI_QUANT_PRI1/2/3`: GMI write priority quantum threshold fields for groups 0-3. The chunk starts with only the group 2 and group 3 masks for `PRI1`; `PRI2` and `PRI3` are complete in-range.
- `MMEA5_ADDRNORM_BASE_ADDR0-5`, `MMEA5_ADDRNORM_LIMIT_ADDR0-5`, and odd-numbered `MMEA5_ADDRNORM_OFFSET_ADDR1/3/5`: address-range valid bits, legacy MMIO-hole enable, interleave channel/die/socket selectors, interleave address selector, base/limit address fields, destination fabric IDs, and high-address offset enable/value fields.
- `MMEA5_ADDRNORMDRAM_HOLE_CNTL`, `MMEA5_ADDRNORMGMI_HOLE_CNTL`, `MMEA5_ADDRNORMDRAM_NP2_CHANNEL_CFG`, and `MMEA5_ADDRNORMGMI_NP2_CHANNEL_CFG`: DRAM/GMI hole-valid and hole-offset fields plus non-power-of-two channel-size encodings.
- `MMEA5_ADDRDEC_BANK_CFG` and `MMEA5_ADDRDEC_MISC_CFG`: bank masks, bank-group selection/interleave, channel/stack/die/sid/xor selector fields, address-reversal controls, DRAM high-address remap, row-offset, and row-remapping controls.
- `MMEA5_ADDRDECDRAM_*` and `MMEA5_ADDRDECGMI_*`: DRAM and GMI hash controls for banks 0-5, pseudo-channel, secondary pseudo-channel, chip-select 0/1, and harvest enables for channels 0-5 plus secondary channels.
- `MMEA5_ADDRDEC0_*`, `MMEA5_ADDRDEC1_*`, and `MMEA5_ADDRDEC2_*`: three address decoder instances with base addresses for chip-select and secondary chip-select ranges, address masks, chip-select configuration, address bit selectors, column selector low/high fields, and row-mask selectors.
- `MMEA5_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA5_ADDRNORMGMI_GLOBAL_CNTL`: global enables for DRAM/GMI address normalization and non-power-of-two channel configuration.
- `MMEA5_IO_RD_CLI2GRP_MAP0/1` and `MMEA5_IO_WR_CLI2GRP_MAP0/1`: two-bit client-to-group mappings for client IDs 0-31 for IO reads and writes.
- `MMEA5_IO_RD_COMBINE_FLUSH` and `MMEA5_IO_WR_COMBINE_FLUSH`: flush, timer, and threshold fields for IO read/write combining.
- `MMEA5_IO_GROUP_BURST`, `MMEA5_IO_RD_PRI_*`, and `MMEA5_IO_WR_PRI_*`: read/write group burst limits, priority aging, queuing, fixed priority, urgency coefficients/modes, urgency masking for 32 clients, and priority quantum thresholds.
- `MMEA5_SDP_ARB_DRAM`, `MMEA5_SDP_ARB_GMI`, and `MMEA5_SDP_ARB_FINAL`: SDP arbitration mappings for virtual channels, memory/GMI/IO source selection, priority mode, round-robin controls, timeout thresholds, DRAM/GMI grouping, and RRET/WRET return arbitration.
- `MMEA5_SDP_*_PRIORITY`, `MMEA5_SDP_CREDITS`, `MMEA5_SDP_TAG_RESERVE*`, `MMEA5_SDP_VCC_RESERVE*`, `MMEA5_SDP_VCD_RESERVE*`, and `MMEA5_SDP_REQ_CNTL`: SDP port priority fields, credit counts, tag and VC reserve thresholds, and request control bits.
- `MMEA5_MISC` and `MMEA5_MISC2`: relative priority controls across DRAM/GMI/IO arbiters, early write-return enables for VC0-VC7, link-manager dynamic mode and thresholds, chip-select favoritism/switching, chip-select group swap, burst-limit data, IO read/write priority enable, and RRET swap mode.
- `MMEA5_LATENCY_SAMPLING`: sampling enable/clear/status, unit ID, MAM/RLC/MGPU selectors, destination ID, SDP tag selection, SDP write flags, sampled latency value, request writer, and write client ID.
- `MMEA5_PERFCOUNTER_LO/HI`, `MMEA5_PERFCOUNTER0_CFG`, `MMEA5_PERFCOUNTER1_CFG`, and `MMEA5_PERFCOUNTER_RSLT_CNTL`: perf-counter low/high readback payloads, event selection, enable/clear, counter ID, and counter-result selection.
- `MMEA5_EDC_CNT`, `MMEA5_EDC_CNT2`, and `MMEA5_EDC_CNT3`: SEC/DED/SED count fields for DRAM read/write command/data/page memories, IO read/write command/data memories, GMI read/write command/data/page memories, RRET/WRET tag memories, and MAM D0-D3 memories.
- `MMEA5_DSM_CNTL`, `MMEA5_DSM_CNTLA`, `MMEA5_DSM_CNTL2`, and `MMEA5_DSM_CNTL2A`: DSM irritator data, single-write enables, error-injection enables, delay selection, and shared injection delay fields for the same command/data/page/tag/MAM memory classes.
- `MMEA5_CGTT_CLK_CTRL`: clock-gating on/off timing, spare fields, soft-stall overrides, light-sleep override, and soft override bits for write/read/return/register paths.
- `MMEA5_EDC_MODE`: count-FED-out, gate-FUE, DED mode, propagated-FED, and bypass fields.
- `MMEA5_ERR_STATUS`: SDP read/write response status, read response data status, read data parity error, clear-error status, busy-on-error, and FUE flag fields.
- `MMEA5_ADDRDEC_SELECT`: DRAM and GMI address-decoder channel start/end fields.
- `MMEA6_DRAM_RD_CLI2GRP_MAP0/1` and `MMEA6_DRAM_WR_CLI2GRP_MAP0/1`: two-bit client-to-group mappings for DRAM reads and writes, client IDs 0-31.
- `MMEA6_DRAM_RD_GRP2VC_MAP`, `MMEA6_DRAM_WR_GRP2VC_MAP`, `MMEA6_DRAM_RD_LAZY`, `MMEA6_DRAM_WR_LAZY`, `MMEA6_DRAM_RD_CAM_CNTL`, and `MMEA6_DRAM_WR_CAM_CNTL`: group-to-VC mappings, lazy accumulation delay/threshold/timeout/idle-max fields, CAM depths, reorder limits, and refill-chain bits.
- `MMEA6_DRAM_PAGE_BURST`: only the visible start of this register in-range, with `RD_LIMIT_LO`, `RD_LIMIT_HI`, and `WR_LIMIT_LO` shift fields. The remaining shift and all masks are after line 35553.

## Control Flow

There is no local control flow. The macros affect execution only after other C code token-pastes register and field names into MMIO helper structures or uses them in direct field extraction/update helpers.

The common consuming flow is:

1. `amdgpu/mmhub_v9_4.c` includes `mmhub_9_4_1_offset.h`, this `mmhub_9_4_1_sh_mask.h`, and `mmhub_9_4_1_default.h`.
2. Code names a register with `SOC15_REG_ENTRY(MMHUB, 0, mmREGISTER)` and a field with `SOC15_REG_FIELD(REGISTER, FIELD)`.
3. `SOC15_REG_FIELD` expands through the generated `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants in this header.
4. Runtime code reads the MMIO register, masks and shifts the value, then updates RAS/EDC counters or logs status.

For the visible EDC fields, `mmhub_v9_4_get_ras_error_count()` iterates table entries built from these macros, extracts `sec_cnt` and `ded_cnt` from a register value, logs nonzero subblock counts, and accumulates corrected/uncorrected error totals. `mmhub_v9_4_query_ras_error_count()` reads EDC counter registers and calls that extraction helper. `mmhub_v9_4_reset_ras_error_count()` reads the same counter registers to reset counters to zero. This runtime control flow is outside the header but depends directly on the EDC mask/shift values in this chunk.

Other register families in this chunk are hardware-definition API surface for MMHUB initialization, tuning, debug, RAS, and diagnostic code. The header itself does not decide which fields are programmed, when counters are sampled, or which interrupt/error status bits are cleared.

## State And Data Effects

This chunk has no writable software state and no side effects at include time. It describes mutable MMHUB hardware state:

- Address normalization state: valid address windows, base/limit ranges, fabric IDs, high-address offsets, legacy hole routing, interleave geometry, DRAM/GMI hole offsets, non-power-of-two channel sizing, and global address-normalization enables.
- Address decode state: bank masks, hash-bit enables, pseudo-channel/chip-select hashing, harvest masks, base/mask/config/select rows for multiple decoder instances, column selectors, and row-mask selectors.
- Arbitration state: client-to-group maps, group-to-VC maps, group burst limits, fixed/aging/queuing/urgency priority terms, urgency masks per client ID, priority quantum thresholds, SDP arbitration mode and request routing, and return-data arbitration preferences.
- Queueing/combine state: IO combine flush controls, lazy request accumulation for MMEA6 DRAM traffic, CAM depths, reorder limits, refill-chain controls, tag reserves, VC reserves, credits, and SDP request control.
- RAS/EDC state: SEC/DED/SED count fields across command/data/page/tag/MAM memories, EDC mode bits, error status flags, and read-to-clear EDC counter registers consumed by MMHUB RAS code.
- Debug and injection state: DSM irritator data, single-write enable bits, error-injection enables and delay selection, latency sampling selectors/status/value fields, perf-counter event/config/result fields, and clock-gating override fields.

Because this is a shift/mask header, these effects occur only when consumer code performs MMIO operations using the constants.

## Dependencies

- The matching register offsets and base-index constants are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk supplies field layout only.
- Default reset values, where present, are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`, not in this slice.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes this exact header and uses `MMEA5_EDC_CNT`, `MMEA5_EDC_CNT2`, `MMEA5_EDC_CNT3`, and later `MMEA6_*` EDC fields through `SOC15_REG_FIELD(...)` for RAS error extraction tables.
- `mmhub_v9_4.c` also depends on the generated offset names for `mmMMEA5_EDC_CNT`, `mmMMEA5_EDC_CNT2`, `mmMMEA5_EDC_CNT3`, `mmMMEA5_ERR_STATUS`, and the corresponding `MMEA6` registers. The field names in this chunk must match those table entries exactly.
- SOC15 register helper macros from `soc15.h`/`soc15_common.h` provide the token-pasting and MMIO-address mechanics that make these masks and shifts usable.
- The MMEA5 and MMEA6 register groups are part of a larger repeated MMEA0-MMEA7 hardware pattern. Adjacent chunks provide preceding `MMEA5` DRAM/GMI priority fields and subsequent `MMEA6` arbitration, EDC, DSM, clock, status, and selector fields.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask compiles cleanly but makes runtime code read, write, clear, or report the wrong hardware bits.
- Shift/mask pairs must agree on low bit and width. This is especially important for packed two-bit client maps, three-bit priority coefficients, eight-bit thresholds, base/limit address fields, address selectors, and EDC counters.
- Macro spelling is API surface. `SOC15_REG_FIELD(MMEA5_EDC_CNT, DRAMRD_CMDMEM_SEC_COUNT)` depends on exactly `MMEA5_EDC_CNT__DRAMRD_CMDMEM_SEC_COUNT_MASK` and `MMEA5_EDC_CNT__DRAMRD_CMDMEM_SEC_COUNT__SHIFT`.
- Repetition across address decoders and ranges is intentional. `MMEA5_ADDRDEC0_*`, `MMEA5_ADDRDEC1_*`, `MMEA5_ADDRDEC2_*`, and `MMEA6_*` groups should not be deduplicated or collapsed because they represent separate hardware registers.
- Some fields are status or clear controls, such as `CLEAR_ERROR_STATUS`, `BUSY_ON_ERROR`, `FUE_FLAG`, EDC count fields, and read-to-clear EDC counter registers used by RAS reset logic. Wrong masks can hide real errors, double-count errors, clear the wrong status, or report false subblock names.
- Error-injection and DSM fields are diagnostic/control fields. Misprogramming them can intentionally corrupt paths, alter timing, or enable single-write test behavior outside intended debug flows.
- Address normalization/decode fields control memory routing. Incorrect base/limit, interleave, hash, harvest, row/column, or chip-select selectors can produce invalid physical addressing or route traffic to the wrong destination fabric/channel.
- Arbitration and priority fields affect performance and fairness. Incorrect client-to-group, urgency, quantum, lazy, CAM, reserve, or SDP arbitration masks can cause starvation, unexpected latency, or unstable tuning behavior.
- The chunk starts and ends mid-register. Treating the visible line range as a complete register catalog would miss required fields for `MMEA5_GMI_WR_PRI_QUANT_PRI1` and `MMEA6_DRAM_PAGE_BURST`.

## Unresolved Cross-Chunk References

- Lines before 33188 contain the `MMEA5_GMI_WR_PRI_QUANT_PRI1` comment and the group 0/group 1 threshold shifts and masks; only group 2/group 3 masks are visible here.
- Lines before 33188 also contain earlier `MMEA5` DRAM/GMI read/write arbitration and priority families needed for a complete MMEA5 arbiter view.
- Lines after 35553 contain the rest of `MMEA6_DRAM_PAGE_BURST`, including `WR_LIMIT_HI__SHIFT` and all four burst-limit masks.
- Lines after 35553 also contain the remaining `MMEA6` DRAM priority, IO/GMI, SDP, miscellaneous, EDC/RAS, DSM, clock-control, status, selector, and later generated MMEA blocks needed for a complete MMEA6 view.
- Register access permissions, reset values, reserved-bit policy, and legal enumerated values are not represented in this shift/mask slice. They must be resolved from the offset/default headers, ASIC register specifications, or consuming driver code.
- The visible `MMEA5_ADDRDEC_SELECT` fields identify start/end channel indices, but the higher-level mapping from those indices to physical memory/fabric topology is outside this chunk.
- The RAS tables in `mmhub_v9_4.c` show concrete use of `MMEA5_EDC_*` fields, but analogous use of most address-decode, arbitration, latency, perf-counter, DSM, and MMEA6 DRAM fields is not visible in this chunk alone.


### chunk_1d1c0ccc2f3e_0016 lines 35554-37920

# Chunk Research: chunk_1d1c0ccc2f3e_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 35554-37920

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comment headings and `#define` constants. There are no functions, structs, enums, storage definitions, includes, include-guard boundaries, or executable statements in this range.

The range contains 2,168 macro definitions: 1,083 `__SHIFT` constants and 1,085 `_MASK` constants. The imbalance is caused by chunk boundaries: the chunk starts inside `MMEA6_DRAM_PAGE_BURST`, after earlier fields from that register, and ends immediately after the first `MMEA6_SDP_VCD_RESERVE0` shift field before its masks and remaining fields appear.

## APIs And Register Macro Surface

The public API surface is the standard AMD generated register-field contract:

- `REGISTER__FIELD__SHIFT` gives a bit offset within a hardware register.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask, usually as an `L`-suffixed hexadecimal constant.
- Exact macro spelling is part of the API because AMDGPU register helpers commonly token-paste register and field names into these symbols.

The visible register families are all under the `MMEA6` prefix, describing the sixth memory-management engine arbiter/address-decoder instance. Major groups in this chunk:

- DRAM QoS tail: completion of `MMEA6_DRAM_PAGE_BURST`, then read/write priority aging, queuing, fixed-priority, urgency, and quantized-priority threshold fields.
- GMI request routing and QoS: read/write client-to-group maps for CID0-CID31, group-to-VC maps, lazy thresholds, CAM controls, page burst limits, aging/queuing/fixed/urgency/quantized priority fields, and per-CID urgency masking for reads and writes.
- Address normalization: `MMEA6_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, odd-index offset registers, DRAM/GMI hole controls, non-power-of-two channel config, and DRAM/GMI global enable/control fields.
- Address decoder shared config: bank config, miscellaneous channel/bank/hash controls, DRAM/GMI address hash selections for bank, pseudo-channel, and chip-select fields, plus DRAM/GMI harvest enable fields.
- Three repeated address decoder instances, `MMEA6_ADDRDEC0`, `MMEA6_ADDRDEC1`, and `MMEA6_ADDRDEC2`: base addresses for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23 and secondary CS pairs, address configs, address selectors, column selectors, and row/memory selectors.
- IO request routing and QoS: read/write client-to-group maps, combine-flush control, group burst control, aging/queuing/fixed/urgency/urgency-masking fields, and quantized priority thresholds.
- SDP arbitration and credit state: DRAM/GMI/final arbiter controls, DRAM/GMI/IO priority fields, tag/response credits, tag reservations for VC0-VC7, and VCC credit reservations. The chunk only begins `MMEA6_SDP_VCD_RESERVE0`.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or perform MMIO. Its constants influence behavior only when included by AMDGPU MMHUB code that combines matching register offsets with these shift/mask definitions.

The hardware flows implied by the field names include:

- Mapping read/write clients into priority groups and virtual channels for DRAM, GMI, and IO paths.
- Applying arbitration policy through aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, quantized priority thresholds, page/group burst limits, and per-CID urgency masks.
- Normalizing and decoding memory addresses into base/limit windows, offsets, channel/bank/chip-select/hash selections, harvested resources, and decoder instance selectors.
- Controlling IO combine flush behavior and SDP arbitration, priority, tag, credit, and virtual-channel reserve policy.

Actual programming order, locking, polling, reset sequencing, legal values, and side-effect semantics are outside this header.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its state effect is contractual: it defines how 32-bit MMHUB 9.4.1 register values are packed for MMEA6.

Consumer writes using these macros can affect hardware routing and scheduling state for DRAM, GMI, IO, address normalization, address decoding, and SDP arbitration. Consumer reads can decode client maps, priority policy, address window/hash/harvest configuration, combine-flush status/control fields, and credit/reserve state.

Dense repeated layouts are common:

- CID maps use 2-bit fields for CID0-CID31 across `MAP0` and `MAP1`.
- Urgency masking registers expose one bit per CID for all 32 clients.
- Priority coefficient registers typically use four group fields.
- Address decoder instances repeat the same CS01/CS23 and SECCS01/SECCS23 layouts across `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`.

## Dependencies

- The matching offset/base-index definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk supplies bit positions and masks but not absolute MMIO addresses.
- Runtime consumers depend on AMDGPU SOC15/MMIO helper conventions such as token-pasted register and field names. These helpers are outside this chunk.
- The semantic source of truth is AMD's generated ASIC register database or hardware documentation. This chunk does not provide reset defaults, access type, legal enumerated values, reserved-bit policy, or write-one-to-clear behavior.
- Neighboring chunks are needed for complete register groups at both boundaries and for the rest of the MMHUB 9.4.1 MMEA6 register block.
- Similar `MMEA*` families in sibling MMHUB headers are useful for comparison, but this 9.4.1 `MMEA6` field map must remain ASIC-specific.

## Risks And Invariants

- Numeric fidelity is the critical invariant. An incorrect shift or mask compiles cleanly but can program or decode the wrong hardware bit.
- Macro names are API. Renaming or changing double-underscore separator structure can break token-pasting users even when values are unchanged.
- Shift/mask pairing must be preserved. This chunk has visible imbalance only because of chunk boundaries, not because the generated file generally omits pairs.
- Repeated decoder and QoS layouts are easy to corrupt with off-by-one generation or copy mistakes. A misplaced `CIDn`, `GROUPn`, `CSnn`, `BANKn`, `ROWn`, or `COLn` field can silently redirect traffic or alter arbitration.
- High-bit masks such as `0x80000000L` and full-byte masks such as `0xFF000000L` are intentional. Consumers should use the established AMD register helpers rather than assuming signed-safe plain integer behavior or single-bit fields.
- Fields named `MASKING`, `MASK`, `FLUSH`, `HARVEST_ENABLE`, `GLOBAL_CNTL`, `DISTRIBUTE_POOL`, `ERREVENT_ON_ERROR`, or `HALTREQ_ON_ERROR` may control hardware policy or reporting behavior. The header exposes bit positions only and cannot confirm side effects.
- Address normalization and decode fields affect memory routing. Mixing these macros with offsets from another ASIC generation or another MMEA instance can produce valid C with invalid hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 35554 contain the start of `MMEA6_DRAM_PAGE_BURST`, including its comment heading and earlier shift fields. This chunk only includes `WR_LIMIT_HI__SHIFT` and the four masks.
- Lines after 37920 continue `MMEA6_SDP_VCD_RESERVE0`, including the remaining VCD reserve shifts and masks.
- Absolute register addresses, base indices, and instance wiring must be resolved from the matching MMHUB 9.4.1 offset header and any register-list initializers.
- Runtime code that programs MMEA6 QoS, address decode, IO combine flush, and SDP credit/reserve policy is outside this slice, so control-flow behavior is inferred from macro names and AMD register-header conventions.
- Reset values, legal field encodings, reserved-bit requirements, and access-side effects require generated default/access metadata or hardware documentation not present in this chunk.


### chunk_33582e97f327_0017 lines 37921-40286

# Chunk Research: chunk_33582e97f327_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 37921-40286

## Scope

This chunk is a generated AMD MMHUB 9.4.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, branches, or direct MMIO access.

The range starts inside the `MMEA6_SDP_VCD_RESERVE0` register, after the first field shift definition, and continues through the end of the `MMEA6` block. It then begins address block `mmhub_ea_mmeadec7` and covers most of the `MMEA7` client grouping, arbitration, priority, address normalization, address hashing, and address decode macro surface. The chunk ends inside `MMEA7_ADDRDEC2_RM_SEL_CS23`, before the mask definitions for that register.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU MMHUB register programming code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,171 visible field macros: 415 under `MMEA6_*` and 1,756 under `MMEA7_*`.

The visible `MMEA6` surface includes:

- SDP VCD reserve and request-control fields for virtual-channel credits, pool distribution, posted-write override behavior, chain override selection for DRAM/GMI, and inner-domain mode.
- Miscellaneous MMEA6 arbitration controls for DRAM/GMI/IO relative priority, early write return per VC0-VC7, link manager dynamic/threshold/delay/idle settings, midchain/last chip-select preference, and write-to-read chip-select switching.
- Latency sampling selectors for DRAM/GMI/IO, read/write/atomic traffic classes, and VC masks for two samplers.
- Performance counter low/high values, compare value, per-counter configuration, result control, trigger selection, enable, clear, and stop-on-saturate fields.
- EDC count, mode, status, and extra count fields for command/data/page/tag memory SEC/DED/SED tracking across DRAM, GMI, IO, MAM, read-return, and write-return paths.
- DSM controls for irritator data, single-write selection, error injection enables, injection delay selection, and global injection delay across the same memory/path families.
- Clock-gating/test controls in `MMEA6_CGTT_CLK_CTRL`, miscellaneous swap/burst/priority fields in `MMEA6_MISC2`, and channel start/end selection in `MMEA6_ADDRDEC_SELECT`.

The `MMEA7` address-block surface includes:

- DRAM and GMI read/write client-to-group maps for CID0-CID31, with two-bit group fields split across MAP0 and MAP1.
- DRAM and GMI group-to-VC maps for four groups, lazy request accumulation controls, read/write CAM depth and reorder limits, page-burst limits, and priority policy registers for age, queuing, fixed, urgency, and quantized priority levels.
- GMI read/write priority urgency masking with per-CID bit masks for CID0-CID31.
- Address normalization ranges `ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, odd offset registers, DRAM/GMI hole controls, and non-power-of-two channel configuration.
- Address-decode bank/misc configuration, DRAM and GMI address hash selectors for BANK0-BANK5, pseudo-channel fields, chip-select fields, and harvest enable controls.
- Address-decoder instances `ADDRDEC0`, `ADDRDEC1`, and the beginning of `ADDRDEC2`, each exposing base addresses for CS0-CS3 and SECCS0-SECCS3, address masks, address configuration for CS01/CS23, bank/row/column selectors, bank5 selectors, and rank-management selectors.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is implied by driver code that combines these macros with matching register offset macros from `mmhub_9_4_1_offset.h`.

The typical consuming flow is:

1. Select an `mmMMEA6_*` or `mmMMEA7_*` register offset and base index from the companion offset header.
2. Use the matching `__SHIFT` and `_MASK` constants from this header to pack, clear, or extract a field value.
3. Read, write, or read-modify-write the 32-bit MMIO register through AMDGPU register helper macros.
4. Preserve unrelated fields in the same register unless the hardware programming sequence explicitly requires a full-register write.

The register groups imply hardware sequencing outside this file. Examples include configuring client/group/VC maps before enabling a traffic policy, setting CAM depth/reorder/lazy accumulation before relying on arbitration behavior, programming normalized address ranges before address decode/hash fields, and using EDC/DSM/error-status fields only in hardware diagnostic or recovery flows.

## State And Side Effects

The macros themselves create no runtime state and perform no reads or writes. They are compile-time constants for 32-bit hardware register bit positions and masks.

When consumed by driver code, the fields represent MMHUB EA state in these areas:

- Virtual-channel credit reservation and request passing behavior for MMEA6 SDP traffic.
- Arbitration policy for DRAM, GMI, and IO traffic, including relative priority, aging, queuing, fixed-priority coefficients, urgency coefficients, urgency masks, page burst limits, CAM depth, reorder limits, and lazy request accumulation.
- Performance counter state and result controls, including counter values, compare values, selection ranges, counter modes, triggers, enable, clear, and saturation handling.
- EDC diagnostic state, including SEC/DED/SED counters, propagation/counting modes, bypass, clear/error status, busy-on-error, and FUE flags.
- DSM and error-injection state for SRAM-like internal memories used by command, data, page, MAM, return-tag, DRAM, GMI, and IO paths.
- Clock gating and low-power override state for MMEA6.
- Address normalization, address hole handling, non-power-of-two channel mapping, address hashing, harvest enable, chip-select base/mask/configuration, bank/row/column bit selection, and rank-management selection for MMEA7 address decoding.

Several fields are status, count, clear, enable, override, or error-injection fields. Their read/write permissions, write-one-to-clear behavior, reset values, and legal enumerations are not encoded in this shift/mask header.

## Dependencies

This header segment depends on the matching MMHUB 9.4.1 offset header for actual register addresses and base indexes. For example, `mmMMEA6_SDP_REQ_CNTL`, `mmMMEA6_MISC`, `mmMMEA7_ADDRDEC2_BASE_ADDR_CS0`, and later global control offsets are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`.

Runtime consumers are AMDGPU MMHUB and memory-management code paths that include generated ASIC register headers and use register helper macros to compose field values. This chunk supplies only field layout; it does not supply register accessors, hardware initialization order, reset values, address-decoder topology decisions, or policy choices.

The semantic source of truth is the hardware register database that generated this file. That database or hardware documentation is required for legal field values, reserved-bit handling, access types, reset defaults, timing rules, and interactions between DRAM/GMI address normalization, hashing, harvesting, and chip-select decoding.

## Risks And Invariants

- Boundary incompleteness: the chunk starts after `MMEA6_SDP_VCD_RESERVE0__VC0_CREDITS__SHIFT` and ends before the `MMEA7_ADDRDEC2_RM_SEL_CS23` mask definitions.
- Shift/mask pairs must stay aligned by exact register and field name. A mismatched shift from one register and mask from another can silently corrupt MMIO programming.
- The repeated `MMEA7_DRAM_*` and `MMEA7_GMI_*` patterns are intentional but not interchangeable. DRAM and GMI have similar register layouts for client maps and priority policy, while address normalization/hash/decode fields have separate DRAM/GMI meanings.
- The repeated `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` layouts are instance-specific. Mechanical edits must preserve decoder instance numbers, CS/SECCS numbering, and CS01/CS23 grouping.
- Many registers pack multiple fields into one 32-bit word. Consumers changing a single field must preserve adjacent fields and reserved bits unless hardware documentation says otherwise.
- Masks using the high bit or full upper ranges, such as `0x80000000L`, `0xC0000000L`, `0xFC000000L`, and `0xFFFFFFFEL`, rely on unsigned 32-bit register semantics. Callers should avoid signedness and widening mistakes when composing values.
- Count, status, clear, busy, FUE, error-injection, and override fields can affect diagnostics or fault handling. The header does not identify destructive, self-clearing, read-only, or write-one-to-clear behavior.
- Address decode and hash fields are high risk because small bitfield errors can remap memory, select the wrong chip select, alter row/bank/column extraction, or interact badly with harvest and NP2 channel configuration.
- Generator spelling is part of the API. Names such as `FAVOUR_*`, `QUEUING_*`, `SECCS*`, and `ADDRDECDRAM/ADDRDECGMI` should not be renamed without updating all consumers.

## Unresolved Cross-Chunk References

- The previous chunk is required for the beginning of `MMEA6_SDP_VCD_RESERVE0`, especially `VC0_CREDITS__SHIFT`.
- The next chunk is required for the remaining `MMEA7_ADDRDEC2_RM_SEL_CS23` mask definitions and later `MMEA7_ADDRDEC2_RM_SEL_SECCS*`, address-normalization global controls, IO client grouping, and any following MMEA7 registers.
- The companion `mmhub_9_4_1_offset.h` file is required to map these shift/mask macros to concrete MMIO offsets and base indexes.
- Driver call sites are required to determine which fields are actively programmed during normal boot, memory topology setup, power management, performance monitoring, diagnostics, or error injection.
- Hardware documentation or the register generator database is required for legal values, reset values, polling requirements, access permissions, reserved-bit policy, and cross-register ordering rules.


### chunk_2e778d538086_0018 lines 40287-42654

# Chunk Research: chunk_2e778d538086_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 40287-42654

## Scope

This chunk is a generated AMDGPU MMHUB 9.4.1 register bitfield header slice. It contains C preprocessor constants for register field shifts and masks, not executable code. The visible definitions cover the tail of the `MMEA7` register group, the `mmhub_pctldec1` `PCTL1_*` block, L1 TLB status/performance counter blocks, the `ATCL2_1_*` ATC L2 block, and the beginning of `VML2PF1_VM_L2_CNTL`.

The chunk starts inside the `MMEA7_ADDRDEC2_RM_SEL_CS23` definition sequence: only the mask macros are visible here; the corresponding shift macros are in the previous chunk. It ends inside the `VML2PF1_VM_L2_CNTL` sequence: several masks are visible, but the remaining masks and subsequent `VML2PF1` registers continue in the next chunk.

## APIs And Exports

The exported interface is a large set of `#define` macros following the AMD register header convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the pre-shifted mask for the same field.

There are no C functions, structs, enums, inline helpers, or include guards introduced in this slice. These macros are intended to be consumed by AMDGPU register programming code and helper macros that assemble or extract register fields.

Major macro groups visible in this range:

- `MMEA7_ADDRDEC2_RM_SEL_*`, `MMEA7_ADDRNORM*`, and `MMEA7_ADDRDEC_SELECT` describe address decode, channel/rank selection, and DRAM/GMI address normalization controls.
- `MMEA7_IO_*` defines read/write client-to-group mappings, combine flush timers, burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masks for CIDs 0-31, and priority quanta.
- `MMEA7_SDP_*` defines DRAM/GMI/final arbitration, SDP priorities, credits, tag/VCC/VCD reserves, and request control fields.
- `MMEA7_MISC`, `MMEA7_MISC2`, `MMEA7_LATENCY_SAMPLING`, `MMEA7_PERFCOUNTER*`, `MMEA7_EDC_*`, `MMEA7_DSM_*`, `MMEA7_CGTT_CLK_CTRL`, and `MMEA7_ERR_STATUS` define miscellaneous behavior, performance collection, error detection/correction counters, DSM error-injection controls, clock gating controls, and error status bits.
- `PCTL1_*` defines power/deep-sleep and save/restore controls for MMHUB PCTL instance 1, including UTCL2 and slices 0-4.
- `VML1_1_*`, `VML1PL1_*`, and `VML1PR1_*` define L1 TLB status and L1 perf counter configuration/result registers.
- `ATCL2_1_*` defines ATC L2 translation request, cache control/data, status, clock gating, memory light-sleep, DSM injection, transaction limit, and group real-time class fields.
- `VML2PF1_VM_L2_CNTL` begins the VM L2 page-fault/cache control register definition.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. A continuation of `MMEA7` address decoder mask constants.
2. `MMEA7` IO priority, arbitration, perf, EDC, DSM, clock-gating, error, and address-decoder selection constants.
3. A new `// addressBlock: mmhub_pctldec1` section containing `PCTL1` power/deep-sleep and save/restore constants.
4. New L1 TLB and L1 perf counter address blocks for instance `:1`.
5. `ATCL2_1` ATC L2 control/status/cache constants.
6. The opening of the `VML2PF1` VM L2 control address block.

Consumers impose control flow externally by using these masks in register read/modify/write sequences, status polling, invalidation, power-gating, or error injection paths.

## State Represented

The state modeled by these macros is hardware register state in the MMHUB block:

- Address mapping state: rank-map selectors, column/channel selection, DRAM/GMI hash interleave controls, and selectable DRAM/GMI address decoder channel ranges.
- IO arbitration state: read/write client IDs mapped to four groups, group flush timers, group burst limits, aging/queuing/fixed/urgency coefficients, urgency mask bits for 32 client IDs, and priority quanta.
- SDP arbitration state: DRAM/GMI/final selection and priority values, credit counters, reserve thresholds, and request routing/control fields.
- Observability state: latency sampling selectors and counters, MMEA7 perf counter low/high/config/result-control fields, L1 perf counter config/result fields, and TLB/cache busy/parity status bits.
- Reliability and injection state: EDC counts, DED/SEC counters, DSM irritator data, single-write enables, error injection enables, injection delays, FUE testing, error status clearing, and parity error flags.
- Power and clock state: PCTL power-gating enable, deep-sleep allow/override/ignore bitmaps, clock-gating delays, light-sleep setup/hold, soft override/stall override bits, slice DS allowance, and register save ranges/exclusion sets.
- ATC/VM translation cache state: ATC L2 translation request counts, host translation request counts, invalidation mode, cache bank/update/VMID mode, cache data registers, ATS credits, IFIFO transaction limits, and VM L2 cache/PDE/PTE mode bits.

## Dependencies

This header slice depends on the generated AMD ASIC register ecosystem:

- Register address/name macros are expected to live in companion MMHUB headers, typically the matching `*_d.h` file for offsets and base instances. This chunk only supplies shifts and masks.
- Callers rely on local AMDGPU register helper macros/functions to combine these `__SHIFT` and `_MASK` constants with values and register offsets.
- The names encode hardware instances (`MMEA7`, `PCTL1`, `VML1_1`, `VML1PL1`, `VML1PR1`, `ATCL2_1`, `VML2PF1`), so correct use depends on matching the same MMHUB 9.4.1 IP version and instance addressing.
- Many repeated patterns assume consistent pairing of shift and mask macros. Any generated-code consumer that derives field widths from masks also depends on the masks being complete and non-overlapping within each 32-bit register.

## Risks

- The chunk boundaries split register definitions. `MMEA7_ADDRDEC2_RM_SEL_CS23` is incomplete at the start and `VML2PF1_VM_L2_CNTL` is incomplete at the end, so standalone analysis of this chunk cannot verify those full register field sets.
- These macros directly affect low-level hardware programming. Incorrect values in address decode, interleave, client grouping, arbitration, or priority fields can cause memory routing errors, QoS regressions, stalls, or hard-to-debug GPU hangs.
- Power-management fields in `PCTL1_*`, `MMEA7_CGTT_CLK_CTRL`, and `ATCL2_1_ATC_L2_CGTT_CLK_CTRL` can alter deep sleep, power gating, clock gating, and register save behavior. Misuse can leave hardware inaccessible, improperly restored, or unable to enter/exit low-power states.
- EDC/DSM/error-injection controls expose deliberate fault-injection paths and error counter manipulation. Production code must avoid enabling injection or clearing status unintentionally.
- Status fields such as `BUSY`, `PGFSM_CMD_STATUS`, parity error bits, and context-domain busy masks require correct polling semantics outside this header. The mask constants alone do not document whether fields are write-one-to-clear, sticky, or read-only.
- Large repeated bitmaps such as `CID0..CID31`, `DS0..DS16`, and slice `0..4` save-range registers are prone to copy/paste or generation drift. The visible masks appear patterned, but semantic validation requires the source register specification.

## Unresolved Cross-Chunk References

- Previous chunk should contain the missing `MMEA7_ADDRDEC2_RM_SEL_CS23__*__SHIFT` lines and earlier `MMEA7_ADDRDEC2_*` address decoder definitions, including the context for `RM0/RM1/RM2`, `CHAN_BIT`, and row-MSB inversion fields.
- Previous chunks likely define the beginning of the `MMEA7` address block and related register offsets; this slice only sees the tail of that block.
- Next chunk completes `VML2PF1_VM_L2_CNTL` masks after `PDE_FAULT_CLASSIFICATION_MASK` and should contain `CONTEXT1_IDENTITY_ACCESS_MODE_MASK`, `IDENTITY_MODE_FRAGMENT_SIZE_MASK`, `L2_PTE_CACHE_ADDR_MODE_MASK`, and subsequent `VML2PF1` VM L2 registers.
- Register offsets, reset values, access permissions, side effects, and enumerated field meanings are not present in this `sh_mask` slice and must be resolved from companion generated headers or hardware documentation.


### chunk_ac6b19d5fdb9_0019 lines 42655-45068

# Chunk Research: chunk_ac6b19d5fdb9_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 42655-45068

## Scope

This chunk is the final generated-style slice of the AMD MMHUB 9.4.1 shift/mask register header. It contains C preprocessor constants only: register-field `__SHIFT` values, register-field `_MASK` values, address-block comments, and the closing `#endif`. There are no functions, structs, enums, includes, or runtime statements.

The range defines 2,049 macros: 1,023 shift constants and 1,026 mask constants. It starts mid-register, with the final three `VML2PF1_VM_L2_CNTL` mask constants carried over from the previous chunk, then covers the remainder of the file through the final `VML2PR1` performance-counter register fields.

## APIs And Data Defined

The exported API is a large set of preprocessor symbols using the generated naming contract `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code and register helper macros can token-paste these names with matching offset constants from `mmhub_9_4_1_offset.h`.

Major register families in this chunk:

- `VML2PF1_VM_L2_*`: L2 cache and VM walker control/status fields, including L1/L2 invalidation controls, L2 cache partition/update/effective-size controls, busy/parity status bits, dummy-page fault controls and addresses, protection-fault control/status/address/default-address fields, identity aperture ranges, identity physical offsets, RT class mapping, reserved CID bank selection, cache parity control, and L2 clock-gating controls.
- `mmhub_utcl2_vml2vcdec:1` / `VML2VC1_VM_*`: virtual-context controls for contexts 0-15, context disable bits for 16 contexts, invalidation engine semaphore/request/ack/address-range fields for engines 0-17, and page-table base/start/end address pairs for contexts 0-15.
- `mmhub_utcl2_vmsharedpfdec:1` / `VMSHAREDPF1_*`: PF-visible shared aperture and memory-top registers, MMIO base/limit, PCI control/arbitration, top-of-DRAM and TOM2 fields, framebuffer offset, system-aperture default address fields, steering, virtual reset request bits, memory power light-sleep setup/hold, cacheable DRAM aperture, local HBM aperture, local HBM lock, XGMI LFB region/size, and cacheable DRAM enable.
- `mmhub_utcl2_vmsharedvcdec:1` / `VMSHAREDVC1_*`: shared virtual-context framebuffer, AGP, system aperture, and MX L1 TLB control fields.
- `mmhub_utcl2_vmsharedhvdec:1` / `VMSHAREDHV1_*`: hypervisor/SR-IOV controls for VF framebuffer size/offset registers, IOMMU controls, MARC base/relocation/length ranges, PCIe ATS controls for PF and VFs 0-15, UTCL2 clock-gating controls, active function ID, and XGMI GPU IOV enables for PF and VFs 0-15.
- `mmhub_utcl2_atcl2pfcntrdec:1` and `mmhub_utcl2_atcl2pfcntldec:1`: ATC L2 performance counter result and control fields, including low/high counter words, compare value, event select start/end, mode, enable, clear, result select, triggers, global enable/clear, and stop-on-saturate.
- `mmhub_utcl2_vml2pldec:1` and `mmhub_utcl2_vml2prdec:1`: VM L2 performance counter control fields for counters 0-7 and result fields for the selected counter.

The repeated context and engine blocks are part of the public macro surface. For example, `VML2VC1_VM_CONTEXT0_CNTL` through `VML2VC1_VM_CONTEXT15_CNTL` share a field layout, while invalidation engines 0-17 share semaphore/request/ack/address-range layouts. Exact numbering and spelling matter because helper macros do not discover these fields structurally.

## Control Flow

There is no local runtime control flow. The file never branches, loops, calls functions, or accesses memory. Its constants affect compiled control flow only indirectly through consumers that program or decode MMHUB registers.

Typical downstream flow is:

1. An MMHUB 9.4.1 implementation includes the offset header for register addresses and this shift/mask header for field layout.
2. Register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15-style macros combine a register token and field token into these generated macro names.
3. Driver code builds 32-bit MMIO values for L2 cache control, VM context setup, TLB/cache invalidation, aperture programming, SR-IOV/HV setup, ATS control, or performance-counter setup.
4. Hardware interprets the programmed bits according to these field positions and masks; status and counter reads are decoded by the same constants.

For invalidation, the visible macro families encode a multi-register handshake shape: per-engine semaphore fields, request fields carrying VMID bitmaps and flush options, acknowledgement fields, and optional address-range registers.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its state impact is contractual: it describes how 32-bit hardware register values are packed.

Hardware state represented by this chunk includes:

- VM L2 cache enablement, invalidation mode, cache size/partition behavior, parity reporting/injection-related controls, and clock-gating overrides.
- Protection-fault interrupt/default behavior, retry/no-retry interrupt selection, crash-on-fault bits, fault status fields, and recorded logical/default physical page addresses.
- Per-context VM enablement, page-table depth and block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute faults.
- Per-context page-table base, start, and end address registers split into low 32-bit and high nibble fields.
- Per-engine invalidation request, acknowledgement, semaphore, and address-range state for 18 invalidation engines.
- PF/shared physical apertures, system/AGP/framebuffer ranges, HBM/local memory windows, cacheable DRAM apertures, XGMI local framebuffer settings, and memory power timing fields.
- Hypervisor-visible SR-IOV and GPU IOV state, including VF framebuffer size/offset registers, active function ID, VF/PF XGMI enable bits, ATS enable bits, and MARC window definitions.
- ATC L2 and VM L2 performance-monitor state, including counter selection, event range, modes, trigger conditions, saturation behavior, and 48-bit counter/compare values split over low/high registers.

Incorrect constants here would not corrupt process memory by themselves, but they can make consumer code program the wrong hardware bits. In this range, that could break VM context isolation, address translation invalidation, fault reporting, SR-IOV partitioning, aperture setup, ATS behavior, or performance-counter diagnostics.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mm...` register addresses and base-index constants for these field layouts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many same-named registers, such as `mmVML2PF1_VM_L2_CNTL2_DEFAULT`, `mmVML2VC1_VM_CONTEXT0_CNTL_DEFAULT`, `mmVMSHAREDHV1_MC_VM_XGMI_GPUIOV_ENABLE_DEFAULT`, and performance-counter defaults.
- AMDGPU register helper macros outside this header provide the token-pasting and masking mechanics used by runtime code. This header only exposes masks and low-bit shifts; it does not expose absolute MMIO addresses or helper functions.
- Adjacent MMHUB 9.4.1 chunks define earlier address blocks and the beginning of `VML2PF1_VM_L2_CNTL`. This chunk starts after most of that register's shifts/masks and therefore depends on the prior chunk for the complete `VML2PF1_VM_L2_CNTL` field list.
- Sibling ASIC-generation headers contain similar VM L2, shared VM, HV, ATS, and performance-counter families. They are useful for comparison, but consumers must use the MMHUB 9.4.1 offsets and masks together.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can silently alter adjacent VM, fault, aperture, SR-IOV, ATS, invalidation, or performance-counter fields.
- Macro spelling is API. Token-pasting consumers depend on exact register and field names, including context numbers, invalidation engine numbers, VF indices, and suffixes such as `_LO32`, `_HI32`, `_LSB`, `_MSB`, `_LO`, and `_HI`.
- Repeated layouts must remain aligned across instances. The context 0-15, invalidate engine 0-17, VF 0-15, MARC 0-3, and performance-counter 0-7 blocks are highly regular; generator or manual drift in a single instance would compile cleanly but target the wrong hardware bit.
- Register address pairing is mandatory. These symbols are only field layouts and must not be mixed with offsets from another MMHUB generation or another register instance.
- The chunk includes both control and status fields. Callers must preserve register-specific read/write semantics from hardware documentation and runtime code; this header does not indicate whether a bit is write-one-to-clear, read-only, sticky, privileged, or destructive.
- Broad all-bit masks such as `0xFFFFFFFFL` and dense VF/VMID bitmaps need correct integer width handling in consumers. The generated constants use an `L` suffix, so cross-architecture code should continue to use the existing register helper APIs rather than ad hoc signed arithmetic.
- The final `#endif` closes the header include guard, but the opening guard and most include-level context are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 42655 define the start of `VML2PF1_VM_L2_CNTL`; this chunk contains only its trailing masks for `CONTEXT1_IDENTITY_ACCESS_MODE`, `IDENTITY_MODE_FRAGMENT_SIZE`, and `L2_PTE_CACHE_ADDR_MODE`.
- Earlier chunks define the preceding `ATCL2_1` and other MMHUB address blocks. This final chunk continues from those generated blocks into `mmhub_utcl2_vml2pfdec:1`, `vml2vcdec:1`, shared PF/VC/HV blocks, and performance-counter blocks.
- Runtime users of these macros are outside this slice. A complete file-level analysis needs the matching offset/default headers and MMHUB 9.4.1 implementation files to determine which fields are actively programmed, only decoded, or unused.
- The chunk ends with the file-level `#endif`, so there is no following source chunk. Any unresolved symbols after this point are dependencies in other headers or C files, not later parts of this header.

