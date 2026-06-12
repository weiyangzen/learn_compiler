# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1fd18afd670a_0001: lines 1-2367
- chunk_2102d98e6b7b_0002: lines 2368-4721
- chunk_e9e39746a578_0003: lines 4722-7088
- chunk_53e2d305d645_0004: lines 7089-9436
- chunk_70c2ffcd173f_0005: lines 9437-11755
- chunk_39b1e3c71f7c_0006: lines 11756-14073
- chunk_5597b418b6c7_0007: lines 14074-16398
- chunk_e725d8f2bb13_0008: lines 16399-18719
- chunk_727f9cfdaf5c_0009: lines 18720-21070
- chunk_dd7fb2dd355a_0010: lines 21071-22628

## Synthesized Findings

### chunk_1fd18afd670a_0001 lines 1-2367

# Chunk Research: chunk_1fd18afd670a_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`  
Line range: 1-2367

## Scope

This chunk is the opening portion of a generated AMD GPU MMHUB 1.8.0 register shift/mask header. It contains the license, include guard, and the first 2,177 preprocessor definitions for bit positions and bit masks. The covered register space starts at `aid_mmhub_dagb_dagbdec0`, fully describes the visible `DAGB0` read/write DAGB decoder fields, begins `aid_mmhub_dagb_dagbdec1`, and ends mid-definition in `DAGB1_RD_VC4_CNTL`.

The file is declarative hardware metadata, not executable code. It supplies `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask tests, and direct bitwise updates with the constants needed to encode and decode 32-bit MMHUB registers.

## APIs And Entry Points

- Include guard API: `_mmhub_1_8_0_SH_MASK_HEADER` protects this header from duplicate inclusion.
- Public macro naming convention: each hardware register field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Primary consumer pattern: `REG_FIELD_SHIFT(reg, field)` and `REG_FIELD_MASK(reg, field)` in `amdgpu.h` paste the register and field tokens into these macro names. `REG_SET_FIELD(orig, reg, field, value)` clears `reg__field_MASK` in `orig` and ORs the shifted field value; `REG_GET_FIELD(value, reg, field)` masks and shifts back down.
- Paired register-address dependency: this header intentionally does not define register addresses. The matching `mmhub_1_8_0_offset.h` provides `regDAGB*` offsets and `_BASE_IDX` values for the same register names.
- Direct in-tree include visible for this exact header: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes both `mmhub_1_8_0_offset.h` and this mask header.

## Register Groups Covered

- Lines 27-746 define `DAGB0` read-side fields for `RDCLI0` through `RDCLI15`, read control, GMI control, address DAGB, output burst and lazy timer controls, clock-gating controls, address-client burst/timer tables, virtual-channel controls, read misc credit pools, TLB and read-return credits, read-client pending status registers, and no-alloc override registers.
- Lines 747-1590 define `DAGB0` write-side counterparts for `WRCLI0` through `WRCLI15`, write control, GMI control, address and data DAGB controls, address/data client burst and lazy timer tables, write virtual-channel controls, write misc credits, OSD and atomic FIFO credits, GPU snoop override registers, write-client pending status registers, DBUS pending status registers, and no-alloc override registers.
- Lines 1591-1771 define common `DAGB0` control/status/diagnostic fields: delay programming, global misc control, crossbar/interrupt/FC/UAT/HD activity selectors, fatal error control/clear/status registers, FIFO and credit fullness status, performance counter low/high result registers, performance counter selector/configuration registers, result control, and L1 TLB register read/write helper fields.
- Lines 1786-2367 begin `aid_mmhub_dagb_dagbdec1` with the `DAGB1` read-side structure. This chunk covers `RDCLI0` through `RDCLI15`, read control, GMI control, address DAGB, output burst/lazy timer controls, read clock-gating controls, address-client burst/timer tables, `RD_VC0_CNTL` through `RD_VC3_CNTL`, and the first four shift macros for `RD_VC4_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. Its "flow" is structural:

1. The C preprocessor accepts or skips the body based on `_mmhub_1_8_0_SH_MASK_HEADER`.
2. Consumers include this header after or alongside the MMHUB offset header.
3. Driver code names a register and field through `REG_SET_FIELD`, `REG_GET_FIELD`, direct `*_MASK` bit operations, or direct shifts.
4. The preprocessor expands token-pasted field names to this header's constants.
5. MMIO read/write helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` move the encoded values to or from hardware registers defined by the paired offset header.

The visible `mmhub_v1_8.c` consumer uses the paired DAGB register offsets for `mmhub_v1_8_init_snoop_override_regs()`: it computes the spacing from `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE`, iterates DAGB instances, and sets SDMA bit 15 in `WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE`. The masks in this chunk define those registers as 32-bit `ENABLE` fields, although that function uses a literal bit for the SDMA client.

## State And Data Flow

- The constants describe packed 32-bit hardware state. Each register field has a shift count and a mask; consumers are responsible for keeping field values within the mask width before shifting.
- `RDCLI*` and `WRCLI*` client entries share a repeated layout: virtual channel, TLB-credit checking, high/low urgency thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD fields.
- Read and write DAGB control registers hold arbitration and scheduling state such as SCLK frequency encoding, bandwidth windows, IO level override/compliance, shared VC count, jump-ahead behavior, DAGB enable bits, self-init disable, `WHOAMI`, and jump mode.
- Burst and lazy timer registers pack 4-bit entries for virtual channels or client groups into one 32-bit value. The `_MAX_BURST0`/`_LAZY_TIMER0` groups cover clients 0-7, while the `1` variants cover clients 8-15.
- VC control registers pack storage/EA credits, bandwidth limiter enables and values, OSD limiter enable, and max OSD fields.
- Pending/full/status registers generally expose wide or full-width busy/full bitmaps. Examples include `*_PENDING__BUSY_MASK` values of `0xFFFFFFFFL`, FIFO full/empty status, and credit-full registers.
- Fatal error status fields distinguish conditions such as poisoned TLP, poisoned completion, illegal CDB/HCDB/NCB packets, OSD errors, bad TLP/EA returns, and route/flow-specific error fields. Control and clear registers expose full-width `ENABLE` or `CLEAR` fields.
- Performance counter config fields select events, read/write path, clients, virtual channels, source, and engine, while result registers expose low/high counter values.

## Dependencies

- `mmhub_1_8_0_offset.h` is required for register addresses matching these field names.
- `amdgpu.h` supplies `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which rely on this exact macro naming convention.
- SOC15 register helpers from the AMDGPU driver stack perform the actual MMIO access. This chunk only provides bit encoding constants.
- Hardware register layout is an external dependency. The header appears generated from AMD ASIC register descriptions; manual changes risk diverging from the hardware spec and from adjacent generated headers.
- Similar MMHUB generation families exist in the same directory (`mmhub_1_7`, `mmhub_2_*`, `mmhub_3_*`, `mmhub_4_*`, `mmhub_9_*`), and several share matching DAGB field layouts. Cross-version similarity can help infer repeated patterns but should not be treated as proof for this ASIC without the exact header.

## Risks And Edge Cases

- The line range ends inside `DAGB1_RD_VC4_CNTL`. Only `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, and `MAX_BW` shift macros are visible here; the remaining shifts and all masks for this register are in the next chunk.
- Field values are not range-checked by these macros. `REG_SET_FIELD` masks after shifting, so oversized field values are truncated silently.
- Many registers are repeated client tables with nearly identical layouts. Copy/paste or generation drift in one client definition could be hard to notice during review because most blocks look intentionally repetitive.
- Direct bit manipulation, as seen in the snoop override consumer, can bypass the named field semantics. It is correct only if the literal bit position matches the hardware client map.
- Full-width masks use `0xFFFFFFFFL`. On normal kernel targets this is usable as a 32-bit register mask, but signedness and integer promotion should be considered in any new arithmetic using these constants.
- The header only names bit positions and masks, not access permissions, reset values, volatile behavior, side effects, or required programming order. Those constraints must come from hardware documentation or from driver sequencing code.
- Clock-gating and low-power override fields (`*_CGTT_CLK_CTRL`) can affect hardware availability; incorrect writes could alter gating behavior, but this chunk does not contain the policy code that writes them.
- Fatal error control/clear/status fields are sensitive diagnostics. Confusing clear bits with status bits, or writing full-width values without a mask-aware sequence, could lose error state.

## Unresolved Cross-Chunk References

- `DAGB1_RD_VC4_CNTL` continues immediately after line 2367 with additional shift macros and masks.
- The rest of `DAGB1` read-side groups, all `DAGB1` write-side groups, later DAGB instances, and additional MMHUB blocks are outside this chunk.
- The final `#endif` for `_mmhub_1_8_0_SH_MASK_HEADER` is outside this line range.
- Runtime behavior depends on consumer code in `mmhub_v1_8.c` and shared AMDGPU register helpers, most of which operate on fields outside this specific chunk.
- Address definitions, reset defaults, and any generated enum meanings are outside this file or outside this chunk; this range should be merged with offset/default/enum research before drawing per-file conclusions.


### chunk_2102d98e6b7b_0002 lines 2368-4721

# Chunk Research: chunk_2102d98e6b7b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 2368-4721

## Scope

This chunk is part of a generated AMD MMHUB 1.8.0 register field mask/shift header. It contains only C preprocessor constants, not executable code. The exported API surface is a large set of `#define` symbols with the forms:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The range begins in the middle of the `DAGB1_RD_VC4_CNTL` register definition and ends in the middle of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`. Complete per-register coverage for those two boundary registers requires adjacent chunks.

## APIs And Macro Surface

The visible symbols primarily describe DAGB read/write client configuration, credit accounting, status, error, and performance-monitor registers for the `aid_mmhub_dagb_dagbdec1` and the beginning of `aid_mmhub_dagb_dagbdec2` address blocks.

Major groups in this chunk:

- `DAGB1_RD_VC4_CNTL` tail plus complete `DAGB1_RD_VC5_CNTL` through `DAGB1_RD_VC7_CNTL`: read virtual-channel credit, bandwidth, and outstanding-request fields.
- `DAGB1_RD_CNTL_MISC`, `DAGB1_RD_TLB_CREDIT`, `DAGB1_RD_RDRET_CREDIT_CNTL`, and `DAGB1_RD_RDRET_CREDIT_CNTL2`: read-side pool, TLB, return FIFO, IO/GMI, and virtual-channel credit fields.
- `DAGB1_RDCLI_*_PENDING`, `DAGB1_RDCLI_NOALLOC_OVERRIDE`, and `DAGB1_RDCLI_NOALLOC_OVERRIDE_VALUE`: full-width pending/busy bitmaps and client no-allocate override enable/value fields.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: per-write-client virtual channel, TLB credit checking, urgent thresholds, max/min bandwidth controls, OSD limiter, and max outstanding fields.
- `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, `DAGB1_WR_ADDR_DAGB`, `DAGB1_WR_DATA_DAGB`, output-DAGB, address-DAGB, and data-DAGB max-burst/lazy-timer registers: write path timing, burst, jump-ahead, DAGB enable, client, and virtual-channel tuning.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`: write virtual-channel credit and bandwidth fields using the same layout as read virtual-channel controls.
- `DAGB1_WR_CNTL_MISC`, `DAGB1_WR_TLB_CREDIT`, `DAGB1_WR_DATA_CREDIT`, `DAGB1_WR_MISC_CREDIT`, `DAGB1_WR_OSD_CREDIT_CNTL1/2`, and `DAGB1_WR_ATOMIC_FIFO_CREDIT_CNTL1`: write pool, TLB, data, OSD, deadlock, and atomic FIFO credit sizing.
- `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE` and `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE_VALUE`: 16-bit write-client snoop override enable/value bitmaps.
- `DAGB1_WRCLI_*_PENDING`, including DBUS ask/go pending: write-side pending/busy bitmaps.
- `DAGB1_DAGB_DLY`, `DAGB1_CNTL_MISC`, and `DAGB1_CNTL_MISC2`: DAGB delay selector fields, EA virtual-channel remaps, bandwidth-cycle parameters, urgent controls, clock-gating disables, busy-disable bits, swap control, HDP CID, and read-return FIFO deadlock credits.
- `DAGB1_FATAL_ERROR_*`: fatal-error filter, clear, and status fields for valid bit, CID, address, tag, VF/VFID, space/IO/size/debug/fed flags, noalloc, unit ID, op, security level, TMZ, snoop, invalidate, NACK, read-only, memlog, and EOP status.
- `DAGB1_FIFO_EMPTY`, `DAGB1_FIFO_FULL`, `DAGB1_WR_CREDITS_FULL`, and `DAGB1_RD_CREDITS_FULL`: packed hardware status bitmaps.
- `DAGB1_PERFCOUNTER_LO/HI`, `DAGB1_PERFCOUNTER0_CFG`, `DAGB1_PERFCOUNTER1_CFG`, `DAGB1_PERFCOUNTER2_CFG`, and `DAGB1_PERFCOUNTER_RSLT_CNTL`: performance counter values, compare value, selectors, modes, enable/clear controls, start/stop triggers, and stop-on-saturate control.
- `DAGB1_L1TLB_REG_RW`: L1 TLB register read/write control, VMID exception interrupt control, write-data parity check, disable read-return check, and reserved field.
- `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, `DAGB2_RD_*`, `DAGB2_RD_VC0_CNTL` through `DAGB2_RD_VC7_CNTL`, and `DAGB2_RDCLI_*_PENDING`: the corresponding DAGB2 read path and read-client fields.
- `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, `DAGB2_WR_CNTL`, `DAGB2_WR_GMI_CNTL`, `DAGB2_WR_ADDR_DAGB`, `DAGB2_WR_OUTPUT_DAGB_*`, `DAGB2_WR_CGTT_CLK_CTRL`, `DAGB2_L1TLB_WR_CGTT_CLK_CTRL`, `DAGB2_ATCVM_WR_CGTT_CLK_CTRL`, and the beginning of `DAGB2_WR_ADDR_DAGB_MAX_BURST0`/`DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`: the beginning of the DAGB2 write path mirror.

Common field layouts repeat across many registers:

- Per-client `RDCLI`/`WRCLI` registers pack `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Virtual-channel control registers pack `STOR_CREDIT`, `EA_CREDIT`, max/min bandwidth enable/value, OSD limiter enable, and max OSD.
- Max-burst and lazy-timer tables pack eight 4-bit client or virtual-channel fields per register at shifts `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, and `0x1c`.
- Clock-gating control registers pack `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors the hardware register block layout:

1. Finish the prior chunk's `DAGB1_RD_VC4_CNTL`, then define the rest of the DAGB1 read virtual-channel and read credit/pending controls.
2. Define DAGB1 write-client, write-channel, write credit, pending, miscellaneous, error, status, performance counter, and L1TLB control masks.
3. Transition at line 3539 to `// addressBlock: aid_mmhub_dagb_dagbdec2`.
4. Define DAGB2 read-client/read-channel controls and pending status.
5. Begin DAGB2 write-client and write output/clock-gating/address-DAGB controls before the chunk cuts off mid-register.

Runtime behavior is supplied by downstream driver code that combines these masks with MMIO register addresses and register access helpers. This file only defines bit positions.

## State Modeled By This Chunk

The macros model hardware-visible MMHUB DAGB state:

- Client routing and arbitration state: `VIRT_CHAN`, urgent thresholds, max/min bandwidth windows, OSD limiter state, max outstanding limits, share-VC settings, IO level override/compliance fields, and jump-ahead controls.
- Credit state: STOR/EA/IO/GMI/pool credits, TLB credits, read-return FIFO credits, data burst credits, OSD credits, atomic FIFO credits, deadlock VC credits, and credit-full status bitmaps.
- Pending/busy state: read and write client ask/go/global-send/TLB/OARB/OSD pending bitmaps plus write DBUS ask/go pending bitmaps.
- DAGB enable and timing state: DAGB enable masks, self-init disable, WHOAMI, jump mode, output DAGB max burst/lazy timer, address/data DAGB per-client max burst/lazy timer, and DAGB delay selection.
- Clock/power-related state: read/write, L1TLB, and ATCVM CGTT clock-control delay/hysteresis/override fields, plus DAGB1 miscellaneous clock-gating disable bits.
- Error and diagnostic state: DAGB1 fatal error filter/clear/status registers, FIFO empty/full masks, write/read credits full masks, performance counter configuration/results, and L1TLB register read/write diagnostics.
- Client override state: DAGB1 read no-allocate override enable/value fields and write GPU snoop override enable/value fields.

## Dependencies

These macros are meaningful only with matching register address definitions, expected to live in the companion MMHUB 1.8.0 address header for the same ASIC register block, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_d.h`. The mask names in this chunk correspond to register-name comments like `DAGB1_WRCLI0` and `DAGB2_RD_CNTL`; code must pair them with the matching `mm...` address symbols from the address header.

Downstream AMDGPU code normally consumes generated mask headers through register access patterns that read a register, clear or set `_MASK` bits, shift field values by `__SHIFT`, and write the result back. This chunk does not define helper macros, enums, register addresses, initialization values, or polling sequences.

The chunk also depends on the naming and layout continuity of adjacent chunks. The first visible lines are only the tail fields of `DAGB1_RD_VC4_CNTL`, and the final visible lines are only part of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`.

## Risks And Edge Cases

- Boundary incompleteness: `DAGB1_RD_VC4_CNTL` lacks its earlier fields in this chunk, and `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0` lacks client 4-7 masks after line 4721. A merger must not treat either register as fully summarized from this chunk alone.
- Repetition risk: DAGB1 and DAGB2 contain many near-identical read/write client and VC field layouts. Automated consumers can accidentally mix DAGB1/DAGB2 prefixes or read/write prefixes while still compiling because the macro names are valid.
- Generated macro parsing risk: field names include double underscores before `SHIFT` but single `_MASK` suffixes for masks. Parsers should distinguish hardware field names from the suffix and should not assume every register has both complete shift and mask lists inside this chunk.
- Hardware tuning sensitivity: bandwidth, urgent, OSD, credit, and max outstanding fields affect arbitration and flow control. Incorrect values can cause performance regressions, stalls, or deadlock-like behavior in the memory hub.
- Status versus control ambiguity: full-width `BUSY`, `EMPTY`, `FULL`, and fatal status masks look like ordinary bitfields but are likely read/status or clear/status registers. Driver writes need hardware-specific semantics not present here.
- Reserved/debug risk: `DAGB1_L1TLB_REG_RW__RESERVE_MASK` and diagnostic/error/performance controls expose low-level hardware paths. Blind writes to reserved or debug fields can cause undefined hardware behavior.
- Interrupt/error handling sensitivity: fatal-error status and clear fields require ordering and acknowledgement rules that are not described by this generated header.

## Unresolved Cross-Chunk References

- The start of `DAGB1_RD_VC4_CNTL` is before line 2368, so this chunk cannot provide the full field set for that register.
- The continuation of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0` is after line 4721, so client 4-7 mask definitions and subsequent DAGB2 write address/data/VC/misc/error/perf fields are unresolved here.
- The `aid_mmhub_dagb_dagbdec1` address-block marker is before this chunk; only the `aid_mmhub_dagb_dagbdec2` transition is visible at line 3539.
- Register offsets, reset values, access permissions, and any enum meanings for multi-bit fields such as `VIRT_CHAN`, `IO_LEVEL`, `SHARE_VC_NUM`, `PERF_MODE`, `START_TRIGGER`, `STOP_TRIGGER`, `OP`, and `SECLEVEL` are not defined in this chunk.
- Runtime sequencing for credit programming, pending-bit polling, fatal-error clearing, performance-counter capture, CGTT clock-control updates, and L1TLB register access is outside this header and must be recovered from driver code or hardware documentation.


### chunk_e9e39746a578_0003 lines 4722-7088

# Chunk Research: chunk_e9e39746a578_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 4722-7088

## Scope

This chunk is a middle slice of the generated MMHUB 1.8.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The visible API consists of register field metadata in the generated AMD style: `REGISTER__FIELD__SHIFT` gives a field low-bit position, and `REGISTER__FIELD_MASK` gives the corresponding packed mask. Consumers combine these macros with matching register address constants from `mmhub_1_8_0_offset.h` and common AMDGPU register helpers.

## APIs And Data Defined

The chunk exports bitfield definitions for MMHUB DAGB register blocks, primarily the tail of DAGB2 write-side controls, the full visible DAGB3 decoder block, and the beginning of DAGB4 read-client controls:

- DAGB2 write address/data throttling and timing: the range starts inside `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`, then defines `DAGB2_WR_ADDR_DAGB_MAX_BURST1`, `DAGB2_WR_ADDR_DAGB_LAZY_TIMER1`, `DAGB2_WR_DATA_DAGB`, and the `DAGB2_WR_DATA_DAGB_MAX_BURST*` and `DAGB2_WR_DATA_DAGB_LAZY_TIMER*` client fields.
- DAGB2 write virtual-channel and credit controls: `DAGB2_WR_VC0_CNTL` through `DAGB2_WR_VC7_CNTL`, `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, `DAGB2_WR_MISC_CREDIT`, `DAGB2_WR_OSD_CREDIT_CNTL1/2`, and `DAGB2_WR_ATOMIC_FIFO_CREDIT_CNTL1`.
- DAGB2 status, diagnostics, and instrumentation: write-client pending vectors, delay selection, global misc controls, fatal-error control/clear/status registers, FIFO and credit-full status, three performance counter config blocks, result control, and `DAGB2_L1TLB_REG_RW`.
- The `aid_mmhub_dagb_dagbdec3` block begins at line 5286. It defines `DAGB3_RDCLI0` through `DAGB3_RDCLI15`, read-side DAGB control, GMI, address DAGB, output burst/timer, read clock-gating controls, per-client read address burst/timer controls, `DAGB3_RD_VC0_CNTL` through `DAGB3_RD_VC7_CNTL`, read credit controls, and read-client pending vectors.
- The same DAGB3 block defines `DAGB3_WRCLI0` through `DAGB3_WRCLI15`, write-side DAGB control, GMI, address DAGB, output burst/timer, write clock-gating controls, per-client write address/data burst/timer controls, `DAGB3_WR_VC0_CNTL` through `DAGB3_WR_VC7_CNTL`, write credit controls, write-client pending vectors, delay controls, misc controls, fatal-error registers, FIFO/credit status, performance counters, and `DAGB3_L1TLB_REG_RW`.
- The `aid_mmhub_dagb_dagbdec4` block starts at line 7033. This chunk includes complete `DAGB4_RDCLI0` and `DAGB4_RDCLI1` field definitions and only the first twelve `DAGB4_RDCLI2` definitions.

The repeated families are intentional hardware-instance APIs. Client fields commonly pack eight 4-bit values per register (`CLIENT0`-`CLIENT7` or `CLIENT8`-`CLIENT15`), virtual-channel controls repeat the same layout for `VC0`-`VC7`, and read/write client controls repeat the same layout for `RDCLI0`-`RDCLI15` and `WRCLI0`-`WRCLI15`.

## Control Flow

There is no runtime control flow in this chunk. The macros affect runtime behavior indirectly when driver code builds or decodes MMIO register values.

Typical consuming flow:

1. MMHUB 1.8 code includes `mmhub_1_8_0_offset.h` for register addresses and `mmhub_1_8_0_sh_mask.h` for field layouts.
2. Driver code uses AMDGPU helpers or direct mask/shift operations to assemble a 32-bit value for a DAGB register.
3. The value is written to hardware, or a status register is read and decoded with the corresponding masks.

The hardware behavior described by this range is arbitration and buffering rather than CPU-side branching: client-to-virtual-channel mapping, urgency thresholds, bandwidth windows, max/min bandwidth enables, outstanding request limits, TLB/data/read-return/OSD/atomic FIFO credits, clock-gating hysteresis/overrides, fatal-error capture, pending-status vectors, and performance-counter selection.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state in the MMHUB DAGB blocks:

- `RDCLI*` and `WRCLI*` fields assign clients to virtual channels and tune urgency, bandwidth, and outstanding-depth behavior.
- `*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, and `*_DATA_DAGB` fields enable DAGB logic, configure jump-ahead/self-init behavior, identify the block with `WHOAMI`, set bandwidth windows, and tune GMI/EA burst and lazy-timer behavior.
- `*_CGTT_CLK_CTRL`, `L1TLB_*_CGTT_CLK_CTRL`, and `ATCVM_*_CGTT_CLK_CTRL` fields describe clock-gating delay, hysteresis, light-sleep override, and software override controls.
- Credit registers describe hardware resource pools for TLBs, data bursts, read returns, OSD paths, atomics, IO/GMI, and deadlock-related virtual channels.
- Pending, FIFO-empty/full, and credit-full fields expose hardware status vectors.
- Fatal-error status registers capture validity, client ID, address low/high bits, tags, VF/VFID, address space/IO/size/debug/fatal-error-delivered flags, unit ID, operation, security level, snoop/invalidate/NACK/RO/memlog/EOP attributes, and related transaction metadata.
- Performance counter registers expose low/high counter bits, compare value, counter selection ranges, mode, enable/clear controls, trigger controls, global clear, and stop-on-saturate behavior.
- `L1TLB_REG_RW` exposes control bits for L1 TLB register read/write, VMID exception interrupt control, write-data parity checking, read-return check disablement, and a broad reserved mask.

Incorrect constants here would not corrupt local C memory, but they can silently program or decode the wrong hardware bitfield in MMHUB arbitration, credit, clock, error, or performance state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` directly includes both `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h` supplies the matching `reg...` address and base-index constants. This chunk supplies only shifts and masks.
- AMDGPU register helper macros depend on the exact generated naming pattern. Token-pasting helpers expect `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings to remain stable.
- Similar DAGB register families appear in adjacent MMHUB generations, but this header is ASIC-specific generated contract data. Values should not be inferred from other generations when maintaining MMHUB 1.8.0.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a shift or mask can alter an unrelated hardware field while still compiling cleanly.
- Macro names are part of the API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated layouts must remain aligned across instances. `DAGB3_RDCLI0`-`15`, `DAGB3_WRCLI0`-`15`, `DAGB3_RD_VC0`-`7`, and `DAGB3_WR_VC0`-`7` compile independently, so copy/paste drift across one instance would be hard to detect from C type checking.
- Several fields intentionally occupy high bits or full-word masks, such as `*_PERFCOUNTER_LO__COUNTER_LO_MASK` and large fatal-address/status masks. Consumers must use unsigned 32-bit register semantics and avoid sign-sensitive assumptions around `0x80000000L` and `0xFFFFFFFFL`-style masks.
- Status and clear registers have different access semantics in hardware, but this header only names bit positions. Driver code must know which fields are write-one-to-clear, read-only, sticky, or reserved from the hardware spec or surrounding implementation.
- The range starts and ends mid-register-family. Completeness checks must include neighboring chunks before deciding a register block is missing fields.
- This is generated-style data; manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 4722 contain the beginning of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`, including the `CLIENT0`-`CLIENT3` shift and mask entries. This chunk starts with the remaining `CLIENT4`-`CLIENT7` masks.
- Earlier lines also contain the beginning of the DAGB2 read-side and write-side blocks, including DAGB2 write control registers before `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`.
- Lines after 7088 complete `DAGB4_RDCLI2` by adding the remaining masks for `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`, then continue through the rest of the DAGB4 decoder block.
- The full header include guard, license, earlier address blocks, later address blocks, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses are not present in this file; they must be resolved through `mmhub_1_8_0_offset.h`.
- The concrete programming paths that set these DAGB credit, arbitration, clock-gating, fatal-error, and performance-counter fields are outside this chunk, principally in MMHUB implementation code and common AMDGPU register helper code.


### chunk_53e2d305d645_0004 lines 7089-9436

# Chunk Research: chunk_53e2d305d645_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 7089-9436

## Scope

This chunk is a generated AMD MMHUB 1.8.0 register shift/mask header slice. It contains 2,185 visible `#define` lines plus register-family comments; there are no C functions, structs, enums, branches, loops, local variables, includes, or executable statements in the requested range.

The range starts in the middle of `DAGB4_RDCLI2`: the `VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH` shift definitions are immediately before line 7089, while this chunk begins with the remaining `DAGB4_RDCLI2` shifts and masks. The range ends in the middle of `MMEA0_GMI_WR_PRI_QUEUING`: only the first `GROUP0_QUEUING_COEFFICIENT__SHIFT` line is visible before the chunk boundary.

The visible API convention is:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` gives the packed bit mask for that field.
- Consumers combine these field constants with register offsets from `mmhub_1_8_0_offset.h`, typically through AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## APIs And Data Defined

The public surface is compile-time macro metadata for MMHUB DAGB4 and MMEA0 register fields.

Major visible register groups:

- `DAGB4_RDCLI2` tail and complete `DAGB4_RDCLI3` through `DAGB4_RDCLI15`: read-client virtual-channel selection, TLB credit checking, urgency thresholds, max/min bandwidth control, OSD limiter enable, and max OSD fields.
- `DAGB4_RD_CNTL`, `DAGB4_RD_GMI_CNTL`, `DAGB4_RD_ADDR_DAGB`, read output/address DAGB burst and lazy-timer controls, read clock-gating controls, `DAGB4_RD_VC0_CNTL` through `DAGB4_RD_VC7_CNTL`, read credit pools, TLB credits, read-return credits, and read-client pending status registers.
- Complete `DAGB4_WRCLI0` through `DAGB4_WRCLI15`: write-client analogs of the read-client bandwidth, urgency, virtual-channel, TLB-credit, and OSD fields.
- `DAGB4_WR_CNTL`, `DAGB4_WR_GMI_CNTL`, `DAGB4_WR_ADDR_DAGB`, `DAGB4_WR_DATA_DAGB`, write output/address/data DAGB burst and lazy-timer controls, write clock-gating controls, `DAGB4_WR_VC0_CNTL` through `DAGB4_WR_VC7_CNTL`, write TLB/data/misc/OSD/atomic FIFO credits, snoop override bits, and write-client pending status registers.
- `DAGB4_DAGB_DLY`, `DAGB4_CNTL_MISC`, and `DAGB4_CNTL_MISC2`: DAGB delay, EA virtual-channel remapping, bandwidth-cycle settings, urgency boost/halt, clock-gating disables, busy-signal disables, swap control, HDP CID, and read-return deadlock credits.
- `DAGB4_FATAL_ERROR_*`, `DAGB4_FIFO_*`, `DAGB4_*_CREDITS_FULL`, `DAGB4_PERFCOUNTER_*`, and `DAGB4_L1TLB_REG_RW`: fatal-error filter/clear/status fields, FIFO and credit status bitmaps, performance-counter select/result controls, and L1 TLB register read/write controls.
- `MMEA0_DRAM_*`: DRAM client-to-group maps for CIDs 0-31 on read and write paths, group-to-VC maps, lazy request accumulation, CAM depth and reorder limits, page-burst limits, priority aging, queuing, fixed priority, urgency, and quantum priority registers.
- `MMEA0_GMI_*`: GMI client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth and reorder limits, page-burst limits, and priority aging. The final GMI queuing register begins but is not complete in this chunk.

Repeated field layouts are prominent:

- `DAGB4_*CLI<n>` registers use the same ten-field layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB4_*_DAGB_MAX_BURST*` and `DAGB4_*_DAGB_LAZY_TIMER*` pack eight 4-bit VC or client fields per 32-bit register.
- `MMEA0_*_CLI2GRP_MAP0/1` pack sixteen 2-bit client-group mappings per register, covering CIDs 0-15 in `MAP0` and CIDs 16-31 in `MAP1`.
- `MMEA0_*_GRP2VC_MAP`, `*_LAZY`, `*_CAM_CNTL`, `*_PAGE_BURST`, `*_PRI_AGE`, and `*_PRI_QUEUING` repeat nearly identical DRAM/GMI and read/write layouts.

## Control Flow

There is no runtime control flow in the chunk. The ordering is declarative and generated: each register comment is followed by one block of shift macros and one block of matching mask macros.

Typical consuming flow outside this header is:

1. MMHUB 1.8 driver code includes `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
2. Code selects an offset such as `regDAGB4_RD_CNTL`, `regDAGB4_FATAL_ERROR_STATUS0`, `regMMEA0_DRAM_RD_CLI2GRP_MAP0`, or `regMMEA0_GMI_RD_LAZY`.
3. Callers encode or decode bitfields by shifting values with `REGISTER__FIELD__SHIFT` and masking with `REGISTER__FIELD_MASK`, often indirectly through `REG_SET_FIELD` or related AMDGPU helpers.
4. Hardware behavior changes in MMHUB request routing, bandwidth arbitration, clock-gating, credit accounting, error reporting, performance counting, or MMEA0 DRAM/GMI scheduling.

Because these are macros, an invalid pair of mask/shift constants generally compiles successfully and fails only as incorrect hardware programming or misleading diagnostics.

## State And Data Effects

The header itself has no mutable software state. It describes mutable MMHUB hardware register state controlled elsewhere.

Hardware state represented by this chunk includes:

- Read and write client routing into virtual channels, client urgency thresholds, TLB credit behavior, bandwidth limit enablement, min/max bandwidth values, OSD limiter enablement, and max OSD quotas.
- Read/write DAGB enablement, jump-ahead behavior, self-initialization disable bits, `WHOAMI` identities, jump mode, VC burst limits, lazy timers, and client-specific burst/lazy settings.
- Clock-gating and light-sleep timing for DAGB, L1TLB, and ATCVM read/write blocks, including `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.
- Read/write VC credit sizing, TLB credits, read-return credits, write data/misc credits, OSD credits, atomic FIFO credits, and full/pending status bitmaps.
- Fatal-error capture and clearing state, including filter number, valid bit, CID, address low/high pieces, tag, VFID/VF, address space, IO/size/debug/fed bits, unit ID, op, security level, TMZ, snoop, invalidation, NACK, read-only, memory-log, and EOP flags.
- Performance counter state for counter low/high values, compare value, selector ranges, modes, enable/clear bits, triggers, clear-all, enable-any, and stop-on-saturate.
- MMEA0 DRAM and GMI grouping state: client-to-group maps, group-to-VC maps, request accumulation delays/timeouts, CAM depths, reorder limits, refill chaining, page-based chaining, page-burst thresholds, aging rates, queuing coefficients, fixed priority, urgency thresholds, and quantum priority weights.

Names containing `STATUS`, `PENDING`, `EMPTY`, `FULL`, `BUSY`, `COUNTER`, `VALID`, or `CREDITS_FULL` are status/readback-oriented by convention. Names containing `CNTL`, `ENABLE`, `DISABLE`, `CLEAR`, `OVERRIDE`, `CREDIT`, `MAP`, `LAZY`, `CAM_CNTL`, `PRI`, `BURST`, `REMAPPING`, or `REG_RW` are programming/control-oriented by convention. Access permissions, reset defaults, write-one-to-clear rules, and legal value ranges are not encoded in this shift/mask header.

## Dependencies

- The matching register address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`; this chunk supplies only field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` directly includes both `mmhub_1_8_0_offset.h` and `mmhub_1_8_0_sh_mask.h`. That driver file programs MMHUB VM aperture, page-table, TLB, cache, protection-fault, clock-gating, and power-gating state through SOC15 register helpers.
- `mmhub_v1_8.c` depends heavily on field macros from the same header set, but the specific `DAGB4_*` and `MMEA0_*` definitions in this chunk are mostly register database surface rather than obvious direct call-site constants in the sampled driver file.
- The offset header confirms corresponding offsets for this chunk's registers, including `regDAGB4_RDCLI2` through `regDAGB4_L1TLB_REG_RW`, `regMMEA0_DRAM_*`, and `regMMEA0_GMI_*`.
- Similar register-family names occur in neighboring generations such as `mmhub_1_7_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_2_3_0_sh_mask.h`; the names and layouts are useful for comparison but must not be mixed with MMHUB 1.8 offsets unless a driver explicitly handles that ASIC generation.
- The authoritative semantics likely come from AMD's generated ASIC register database and hardware documentation. This generated header preserves token names, masks, and shifts but does not explain policy meaning or reset behavior.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently route traffic through the wrong VC, alter credit accounting, hide an error status bit, or program an unintended priority field.
- The chunk starts and ends on partial register definitions. A completeness checker must merge with the previous chunk for all of `DAGB4_RDCLI2` and with the next chunk for all of `MMEA0_GMI_WR_PRI_QUEUING`.
- `DAGB4_RDCLI*` and `DAGB4_WRCLI*` are structurally repetitive and differ mainly by client index and read/write prefix, making generated or manual review vulnerable to off-by-one and prefix-copy errors.
- `MMEA0_*_CLI2GRP_MAP*` fields are dense 2-bit client mappings. Swapping `CID` indexes, DRAM versus GMI prefixes, read versus write prefixes, or `MAP0` versus `MAP1` would still compile while changing hardware request grouping.
- Credit and OSD fields affect flow control. Too-small values can throttle or deadlock traffic; too-large values can overcommit downstream structures. The header does not expose safe programming bounds beyond bit width.
- Clock-gating `SOFT_OVERRIDE`, light-sleep override, and disable-CG bits can affect power management and idle behavior. Misuse may create hangs, excess power, or misleading busy status.
- Fatal-error status fields are split across four registers; address, CID, tag, VFID, operation, security, snoop, and NACK interpretation requires coordinated reads outside this chunk.
- Full-width masks such as `0xFFFFFFFFL` for pending/busy and performance-counter low fields are intentional 32-bit fields, not missing subfield masks.
- Generated spellings are API. Names such as `DAGB`, `ATCVM`, `UTCL2_CID`, `RDRET`, `DBGMSK`, `WRTMZ`, `RDTMZ`, `PRI_QUANT_PRI*`, and `MMEA0` should not be normalized by tooling.

## Unresolved Cross-Chunk References

- `DAGB4_RDCLI2__VIRT_CHAN__SHIFT`, `DAGB4_RDCLI2__CHECK_TLB_CREDIT__SHIFT`, and `DAGB4_RDCLI2__URG_HIGH__SHIFT` are immediately before line 7089, so this chunk only contains the tail of that register's shift list plus its masks.
- Earlier chunks define `DAGB4_RDCLI0`, `DAGB4_RDCLI1`, and the start of `DAGB4_RDCLI2`, as well as the header guard and earlier MMHUB register families.
- `MMEA0_GMI_WR_PRI_QUEUING` begins at the end of the chunk and continues after line 9436; the visible range only includes `GROUP0_QUEUING_COEFFICIENT__SHIFT`.
- The offset header includes additional `MMEA0_GMI_*` priority registers after the visible range, including fixed-priority, urgency, urgency masking, and quantum-priority registers that are not covered here.
- Legal values, reset defaults, privilege/VMID implications, write-one-to-clear behavior, and any sequencing requirements for DAGB or MMEA0 programming are outside this generated `*_sh_mask.h` slice.


### chunk_70c2ffcd173f_0005 lines 9437-11755

# Chunk Research: chunk_70c2ffcd173f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 9437-11755

## Scope

This chunk is a generated-style AMD MMHUB 1.8.0 register field mask header slice. It contains preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include guard boundaries are visible in this range.

The range defines 2,190 `#define` entries and 128 comment/register headings. Each register field is exposed as a pair of compile-time macros using the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these definitions with matching register address macros from `mmhub_1_8_0_offset.h`.

## APIs And Data Defined

The chunk starts inside the `MMEA0_GMI_RD_PRI_QUEUING` register group and continues through the end of the `MMEA0` EA decode block, then enters `addressBlock: aid_mmhub_ea_mmeadec1` and covers the first part of the `MMEA1` block through the beginning of `MMEA1_IO_WR_CLI2GRP_MAP0`.

The `MMEA0` portion defines field metadata for:

- GMI read/write priority controls: queuing, fixed coefficients, urgency coefficients and modes, urgency masking for CIDs 0-31, and quantum priority thresholds.
- IO read/write client grouping and priority controls: CID-to-group maps, combine flush controls, group burst limits, aging, queuing, fixed priority, urgency, urgency masks, and quantum priority thresholds.
- SDP arbitration and request controls: DRAM/GMI/final arbitration burst limits, early switch controls, read-only VC bits, error actions, DRAM/GMI/IO priority values, tag and response credits, tag reserves, VCC/VCD reserves, request pass/chain override bits, block levels, and inner-domain mode.
- MMEA0 miscellaneous and observability registers: relative priority selection, early write return by VC, link manager thresholds and delays, CS favor/switch controls, latency sampling selectors, performance counter low/high payload fields, per-counter configuration, and result-control triggers.
- MMEA0 error and resilience registers: uncorrectable and correctable error status low/high fields, DSM control and error-injection control registers, clock-gating/test control, EDC mode, generic error status, throttle/blocking state, and always-on link manager hysteresis fields.

The `MMEA1` portion defines the same style of metadata for the beginning of the second EA decode instance:

- DRAM read/write CID-to-group maps for CIDs 0-31, group-to-VC maps, lazy request accumulation controls, CAM depth/reorder controls, page burst limits, aging/queuing/fixed/urgency priority controls, and quantum priority thresholds.
- GMI read/write CID-to-group maps for CIDs 0-31, group-to-VC maps, lazy controls, CAM controls, page burst limits, aging/queuing/fixed/urgency controls, urgency masking for CIDs 0-31, and quantum priority thresholds.
- IO read CID-to-group maps for CIDs 0-31 and the first fields of the IO write CID-to-group map for CIDs 0-15.

Many layouts are repeated with predictable read/write and DRAM/GMI/IO variants. Examples include two-register CID maps where CIDs 0-15 and 16-31 use 2-bit fields, four-group priority coefficient layouts using 3-bit fields, urgency mode bits at positions 12-15, quantum threshold registers with four 8-bit thresholds, and urgency mask registers with one bit per CID.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through driver code that uses token-pasting helpers or direct mask/shift expressions to construct, read, or decode MMIO register values.

Typical consuming flow:

1. MMHUB 1.8 driver code includes `mmhub_1_8_0_offset.h` for register addresses and `mmhub_1_8_0_sh_mask.h` for field masks and shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or RAS table helpers with the matching `reg...` address macros.
3. Register values assembled from these masks and shifts are written to MMHUB hardware, or register readback values are decoded for status, RAS, diagnostics, or setup decisions.

Within this line range, the data primarily describes EA arbitration, request grouping, priority and fairness policy, credit reservation, performance counters, latency sampling, error status, and DSM/error-injection fields. It does not implement those policies locally.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The defined constants describe mutable hardware state in the MMHUB EA decode blocks:

- Request routing state maps client IDs to arbitration groups and groups to virtual channels for DRAM, GMI, and IO paths.
- Arbitration state controls burst limits, queue/fixed/urgency priority coefficients, aging rates, urgency masking, request accumulation, CAM depths, reorder limits, chain behavior, and read/write priority values.
- Credit state controls tag limits, response credits, and virtual-channel credit reserves.
- Observability state configures latency samplers and MMEA0 performance counters.
- Error state exposes CE/UE status fields, generic error status, EDC mode, DSM controls, and injection/test knobs.
- Clock and miscellaneous state includes clock-gating override fields, link manager behavior, request blocking, throttle indicators, and always-on link manager fields.

If a field value is wrong, the failure mode is not local memory corruption in this header. The risk is silent hardware misprogramming by consumers: incorrect masks or shifts could route clients to the wrong group, select the wrong VC, misconfigure fairness/urgency, hide or misreport RAS state, or touch reserved/test fields.

## Dependencies

- The direct C consumer visible in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which includes both `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`, supplies the `reg...`, `mm...`, and related address constants. This chunk supplies only field positions and masks.
- AMDGPU register helper macros such as `REG_SET_FIELD`/`REG_GET_FIELD` depend on exact macro spelling in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- RAS registration in `mmhub_v1_8.c` references MMEA CE/UE status register addresses, including `MMEA0` and `MMEA1`; decoding those status payloads depends on the corresponding status masks defined in this header family.
- Similar MMEA layouts appear in other MMHUB generated headers such as `mmhub_2_0_0_sh_mask.h`, but this chunk is hardware-version-specific and should not be assumed interchangeable with another ASIC generation.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can compile cleanly while programming or decoding the wrong hardware field.
- Macro names are an API. Renaming a register or field macro can break token-pasting register helpers even when the numeric value is unchanged.
- Repeated register families must stay aligned across read/write, DRAM/GMI/IO, and MMEA instance variants. Copy/paste drift in a repeated `CID`, `GROUP`, or `VC` field would be hard to detect at compile time.
- CID maps pack 16 two-bit fields per 32-bit register. Consumers must pair `MAP0` with CIDs 0-15 and `MAP1` with CIDs 16-31; using the wrong half silently assigns the wrong clients.
- Urgency mask registers are full 32-bit CID bitmaps. Code that treats them as four-group controls would conflate client-level and group-level policy.
- Several fields expose control over error injection, DSM irritator data, clock/test overrides, request blocking, and throttling. Accidental writes through these masks could affect reliability diagnostics or request forward progress.
- Some fields intentionally use full-width or high-bit masks such as `0xFFFFFFFFL`, `0xFF000000L`, or `0x80000000L`; signedness assumptions in consumers would be unsafe.
- This file has generated-register-header characteristics. Manual edits risk diverging from the authoritative hardware register database and from the paired offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `MMEA0_GMI_WR_PRI_AGE` register group and the `//MMEA0_GMI_RD_PRI_QUEUING` heading. This chunk starts at the remaining `MMEA0_GMI_RD_PRI_QUEUING` field definitions, so the heading for the first visible register is outside the requested range.
- Lines after this chunk complete `MMEA1_IO_WR_CLI2GRP_MAP0` by adding the remaining `CID13_GROUP`, `CID14_GROUP`, and `CID15_GROUP` mask definitions, then continue into `MMEA1_IO_WR_CLI2GRP_MAP1` and later `MMEA1` register groups.
- The full header's include guard, earlier `MMEA0` DRAM/GMI setup groups, later `MMEA1` IO/SDP/error groups, additional MMEA instances, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses, register instance offsets, and base-index metadata are outside this file in `mmhub_1_8_0_offset.h`; this chunk alone cannot locate registers in the MMIO aperture.
- The actual programming policy for arbitration coefficients, priorities, credits, urgency masks, DSM/error injection, and RAS handling is outside this generated mask chunk. The visible consumer search shows the header included by `mmhub_v1_8.c`, but most fields in this range appear to be hardware contract data rather than directly referenced by symbolic name in that file.


### chunk_39b1e3c71f7c_0006 lines 11756-14073

# Chunk Research: chunk_39b1e3c71f7c_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 11756-14073

## Scope

This chunk is part of a generated AMDGPU MMHUB 1.8.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage definitions, or executable code. The visible API is the set of `#define` names for register fields, following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a 32-bit `L` literal.

The chunk begins in the middle of the `MMEA1_IO_WR_CLI2GRP_MAP0` register field list, continues through many `MMEA1` IO arbitration, SDP, error-status, DSM, clock-gating, EDC, and miscellaneous registers, then switches at line 12770 to `addressBlock: aid_mmhub_ea_mmeadec2` and defines the first large portion of `MMEA2` DRAM/GMI/IO arbitration masks through most of `MMEA2_IO_WR_PRI_URGENCY_MASKING`.

## APIs And Register Groups

The exported macro surface in this chunk covers these visible groups:

- `MMEA1_IO_*`: client-to-group mapping for write clients, combine-flush timers, IO group burst limits, read/write priority aging, queuing, fixed priority, urgency coefficients/modes, per-client urgency masking, and quantized priority thresholds.
- `MMEA1_SDP_*`: DRAM/GMI arbiter policy, final SDP arbiter limits, per-target priority controls, tag/response credits, tag and VC reserve registers, request control overrides, miscellaneous request/error behavior, and latency sampling.
- `MMEA1_PERFCOUNTER*`: performance counter low/high result fields and configuration fields for event selection and counter enablement.
- `MMEA1_UE_ERR_STATUS_*` and `MMEA1_CE_ERR_STATUS_*`: uncorrectable and correctable error status fields, including valid flags, captured address bits, memory ID, ECC/poison bits, error-info payload, and error counters.
- `MMEA1_DSM_*`: data storage memory or diagnostic memory control fields for irritator data, single-write enablement, error injection enablement, delay selection, and global inject delay across DRAM, GMI, IO, return-tag, page, command, data, and MAM memories.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, `MMEA1_MISC2`, and `MMEA1_MISC_AON`: clock-gating/soft override fields, EDC mode flags, fatal/error interrupt handling, request blocking/throttling, CSGROUP swap controls, and link-manager always-on hysteresis fields.
- `MMEA2_DRAM_*`: read/write client-to-group maps for CIDs 0-31, group-to-VC maps, lazy timing controls, CAM controls, page burst settings, and read/write priority aging, queuing, fixed, urgency, and quantized priority registers.
- `MMEA2_GMI_*`: the same broad arbitration and priority field families for the GMI path, including per-client urgency masking.
- `MMEA2_IO_*`: IO read/write client-to-group maps, combine-flush controls, group burst limits, and read/write priority controls through the `MMEA2_IO_WR_PRI_URGENCY_MASKING__CID29_MASK_MASK` field at the chunk boundary.

The repeated register families expose regular bit layouts. Client-to-group maps use two bits per client, with CIDs 0-15 in `MAP0` and CIDs 16-31 in `MAP1`. Per-client urgency masking uses one bit per CID across a full 32-bit register. Group priority and quantized priority registers pack four groups into 3-, 4-, or 8-bit fields depending on the register family. SDP VC reserve and tag reserve registers split VC0-VC7 across low/high reserve registers.

## Control Flow

There is no runtime control flow in this chunk. Its "flow" is compile-time inclusion: downstream driver code includes this header, then uses the macros to construct, mask, shift, or decode MMHUB register values. The source ordering follows the hardware register-map order rather than an algorithm:

1. Finish the `MMEA1_IO_WR_CLI2GRP_MAP0` macro set inherited from the previous chunk.
2. Define the rest of the `MMEA1` IO arbitration and SDP-related register fields.
3. Define `MMEA1` status, error, DSM, clock-gating, and miscellaneous register fields.
4. Start a new address block for `aid_mmhub_ea_mmeadec2`.
5. Define `MMEA2` DRAM, then GMI, then IO arbitration and priority register fields.
6. Stop mid-register in `MMEA2_IO_WR_PRI_URGENCY_MASKING`; the final CID30/CID31 mask definitions continue in the next chunk.

## State And Data Model

The only state represented here is hardware state encoded in MMHUB memory-mapped registers. The macros define how callers address individual bit fields inside 32-bit registers:

- Arbitration state: client-to-group assignment, group-to-VC routing, burst limits, lazy timers, CAM policy, fixed/aging/queuing/urgency priority coefficients, quantized thresholds, and combine-flush timers.
- SDP resource state: credits, tag reserves, VC reserves, DRAM/GMI/IO priority fields, request pass/write/atomic overrides, request-chain overrides, block levels, and request blocking/throttle status.
- Error state: status valid bits, address valid bits, captured address fields, memory identifiers, ECC/poison flags, fatal/error interrupt controls, busy-on-error controls, and correctable/uncorrectable counters.
- Diagnostic/injection state: DSM irritator data, single-write toggles, error-injection enablement, inject delay selection, and MAM memory controls.
- Power/clock and misc state: CGTT delay/hysteresis fields, soft stall/override fields, LS override, EDC behavior, link-manager hysteresis, CSGROUP swapping, and request-blocked flags.

These definitions do not allocate memory or hold software state. They are constants consumed by register access helpers elsewhere in the AMDGPU driver stack.

## Dependencies

This chunk depends on surrounding generated register headers for a complete usable MMHUB register interface:

- The paired offset/address header for MMHUB 1.8.0 is needed to know each register's address; this `*_sh_mask.h` file only provides field shifts and masks.
- Earlier chunks provide the header guard, copyright/license, previous address blocks, and the beginning of `MMEA1_IO_WR_CLI2GRP_MAP0`.
- Later chunks provide the remainder of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, further `MMEA2` registers, and the final `#endif`.
- Downstream code likely depends on AMDGPU register helpers such as bitfield composition, `REG_SET_FIELD`-style macros, and MMIO read/write paths, but those consumers are outside this chunk.

There are no included headers, function calls, or type dependencies in the visible range.

## Risks And Edge Cases

- Because this is generated hardware metadata, hand-editing one shift or mask can silently program the wrong MMHUB bit field. The regular two-bit, one-bit, 3-bit, 4-bit, 6-bit, 7-bit, and 8-bit packing patterns should be preserved exactly.
- The chunk starts and ends inside logical register definitions. Any per-file merge must combine adjacent chunks before judging whether `MMEA1_IO_WR_CLI2GRP_MAP0` or `MMEA2_IO_WR_PRI_URGENCY_MASKING` is complete.
- Many register families repeat nearly identical layouts across DRAM, GMI, IO, read, write, `MMEA1`, and `MMEA2`. Copy/paste or generation drift could produce valid-looking macro names with wrong bit positions; consumers would compile successfully but operate on incorrect hardware fields.
- Some fields are status/clear/control bits in the same register, such as error status and request-blocking registers. Using these masks without the matching hardware programming sequence from other driver code may have side effects such as clearing status or enabling interrupts.
- Masks use `L`-suffixed integer constants. This matches the generated AMD style, but consumers should avoid assumptions about signedness beyond normal 32-bit register usage.
- Reserved-field masks are exported for several error/status registers. Treating reserved fields as writable configuration fields could be unsafe unless the hardware programming guide explicitly allows it.

## Unresolved Cross-Chunk References

- `MMEA1_IO_WR_CLI2GRP_MAP0__CID0_GROUP__SHIFT` through `CID4_GROUP__SHIFT` precede line 11756 and must be read from chunk 0005.
- The complete file-level purpose, header guard closure, and any remaining MMHUB address blocks require chunks 0001-0005 and 0007-0010.
- The `MMEA2_IO_WR_PRI_URGENCY_MASKING` register is incomplete in this chunk: `CID30_MASK_MASK` and `CID31_MASK_MASK` appear after line 14073 in chunk 0007.
- Register offsets, reset values, access permissions, and semantic descriptions are not present in this `*_sh_mask.h` chunk; they must be resolved from paired generated offset headers, hardware documentation, and AMDGPU call sites.


### chunk_5597b418b6c7_0007 lines 14074-16398

# Chunk Research: chunk_5597b418b6c7_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 14074-16398

## Scope And Purpose

This chunk is a middle slice of the generated AMD MMHUB 1.8.0 shift/mask header. It defines preprocessor constants for bit positions and bit masks in MMEA2 and MMEA3 MMHUB register fields. There are no C functions, structs, enums, executable statements, include directives, or mutable variables in this range.

The visible API surface is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the raw 32-bit mask for that field.
- Generated field names can legitimately produce doubled names such as `CID0_MASK_MASK`, where the hardware field is named `CID0_MASK` and the suffix denotes the mask macro.

The requested range contains 2,190 `#define` directives: 1,102 visible shift macros and 1,088 visible mask macros. The mismatch is caused by chunk boundaries: the range starts with only the last two mask macros for `MMEA2_IO_WR_PRI_URGENCY_MASKING`, and ends after only the shift macros for `MMEA3_LATENCY_SAMPLING`.

## Register Family Map

- Lines 14074-14075: tail of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, with only `CID30_MASK_MASK` and `CID31_MASK_MASK` visible.
- Lines 14076-14129: `MMEA2_IO_RD_PRI_QUANT_PRI1..3` and `MMEA2_IO_WR_PRI_QUANT_PRI1..3`, each packing group 0-3 threshold fields into byte lanes.
- Lines 14130-14335: `MMEA2_SDP_*` arbitration, final arbiter, priority, credit, tag reserve, virtual-channel credit reserve, and request-control fields.
- Lines 14336-14462: `MMEA2_MISC`, `MMEA2_LATENCY_SAMPLING`, and MMEA2 performance counter low/high/config/result-control fields.
- Lines 14463-14764: MMEA2 uncorrectable/correctable error-status fields, diagnostic single-write and error-injection controls, clock-gating control, EDC mode, general error status, miscellaneous throttling/blocking controls, and always-on link-manager fields.
- Line 14765: address-block marker for `aid_mmhub_ea_mmeadec3`, starting the MMEA3 decoder block.
- Lines 14766-15154: MMEA3 DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation, CAM controls, page burst limits, and priority controls.
- Lines 15155-15673: MMEA3 GMI read/write client grouping, group-to-VC maps, lazy accumulation, CAM controls, page burst limits, priority controls, urgency masking for CIDs 0-31, and quantized priority thresholds.
- Lines 15674-16124: MMEA3 IO read/write client grouping, combine-flush timers, group burst limits, priority controls, urgency masking for CIDs 0-31, and quantized priority thresholds.
- Lines 16125-16381: MMEA3 SDP arbitration, priority, credit, reserve, request-control, and miscellaneous link/arbitration fields.
- Lines 16382-16398: start of `MMEA3_LATENCY_SAMPLING`, with sampler select shifts visible but matching masks outside the requested range.

## APIs And Data Defined

This chunk exports compile-time bitfield definitions for the MMHUB MMEA2 tail and MMEA3 body. It does not define register addresses; those live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`, which is included alongside this header by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`.

Major visible macro groups:

- IO priority quantization: `MMEA2_IO_*_PRI_QUANT_PRI[1-3]` and `MMEA3_{DRAM,GMI,IO}_{RD,WR}_PRI_QUANT_PRI[1-3]` define four threshold byte fields, `GROUP0_THRESHOLD` through `GROUP3_THRESHOLD`.
- Client grouping: `MMEA3_{DRAM,GMI,IO}_{RD,WR}_CLI2GRP_MAP0` maps CIDs 0-15 to groups, and `*_MAP1` maps CIDs 16-31 to groups. Each CID field uses a 2-bit group encoding.
- Group-to-VC routing: `MMEA3_{DRAM,GMI}_{RD,WR}_GRP2VC_MAP` maps groups 0-3 to virtual channels.
- Lazy and combine behavior: DRAM/GMI `*_LAZY` registers expose group delay and request accumulation threshold/timeout/idle-max fields; IO `*_COMBINE_FLUSH` registers expose group timers and `COMB_MODE`.
- Arbitration and burst controls: `*_CAM_CNTL`, `*_PAGE_BURST`, `MMEA3_IO_GROUP_BURST`, `MMEA{2,3}_SDP_ARB_DRAM`, `MMEA{2,3}_SDP_ARB_GMI`, and `MMEA{2,3}_SDP_ARB_FINAL` control depth, reorder limits, refill/page chaining, read/write burst limits, read-only VC bits, and error/halt request behavior.
- Priority scoring: `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, and `*_PRI_URGENCY` define group-level aging, queueing, fixed, urgency coefficient, and urgency-mode fields for DRAM, GMI, and IO read/write arbiters.
- Urgency masking: `MMEA3_GMI_{RD,WR}_PRI_URGENCY_MASKING` and `MMEA3_IO_{RD,WR}_PRI_URGENCY_MASKING` expose one bit per CID 0-31 to mask urgency behavior.
- SDP credit and reservation: `MMEA{2,3}_SDP_CREDITS`, `*_TAG_RESERVE0/1`, `*_VCC_RESERVE0/1`, and `*_VCD_RESERVE0/1` define tag limits, read/write response credits, per-VC tag reservations, per-VC credit reservations, and `DISTRIBUTE_POOL`.
- Request controls: `MMEA{2,3}_SDP_REQ_CNTL` exposes request pass override bits for read/write/atomic, DRAM/GMI chain override bits, `INNER_DOMAIN_MODE`, and request block-level fields.
- Miscellaneous link/arbitration controls: `MMEA{2,3}_MISC` defines relative priority enable bits for DRAM/GMI/IO arbiters, early write return enables for VC0-VC7, link-manager mode/timing fields, and chip-select favor/switch behavior. `MMEA2_MISC2` adds chip-select group swap, IO read/write priority enable, request blocking status/control, and DRAM/GMI throttles.
- Performance counters: `MMEA2_PERFCOUNTER_LO`, `MMEA2_PERFCOUNTER_HI`, `MMEA2_PERFCOUNTER0_CFG`, `MMEA2_PERFCOUNTER1_CFG`, and `MMEA2_PERFCOUNTER_RSLT_CNTL` provide low/high counter storage, compare value, performance selector ranges, mode, enable/clear, trigger, and saturation controls.
- Error and diagnostics: `MMEA2_UE_ERR_STATUS_LO/HI`, `MMEA2_CE_ERR_STATUS_LO/HI`, `MMEA2_ERR_STATUS`, `MMEA2_DSM_CNTL*`, `MMEA2_EDC_MODE`, and `MMEA2_CGTT_CLK_CTRL` define RAS status fields, ECC/parity/fed/poison counters, single-write diagnostic controls, delayed error injection controls, fatal/interrupt behavior, EDC handling, and clock-gating overrides.
- Latency sampling: `MMEA2_LATENCY_SAMPLING` is complete in this chunk; `MMEA3_LATENCY_SAMPLING` starts at the end and is incomplete here.

## Control Flow

There is no runtime control flow in this header slice. The effective control flow is in consumers that combine these constants with MMIO register access helpers:

1. A consumer includes `mmhub_1_8_0_offset.h` for `reg<REGISTER>` address/base-index constants and this file for field masks and shifts.
2. Code reads, writes, or updates a 32-bit register value through SOC15/MMIO helpers.
3. Register-field helper macros paste the symbolic register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
4. The encoded value controls MMHUB hardware routing, arbitration, credit allocation, diagnostic injection, performance counters, or RAS status handling.

The chunk therefore influences execution indirectly: incorrect constants can make otherwise correct C code program the wrong bits, read the wrong status, or clear/report the wrong error condition.

## State And Data Model

The chunk stores no software state. It models hardware state as compile-time constants over 32-bit register words.

Visible hardware state includes:

- Per-CID traffic grouping for MMEA3 DRAM, GMI, and IO read/write clients.
- Per-group virtual-channel selection, queue depths, reorder limits, burst limits, lazy request accumulation, and IO combine-flush timing.
- Per-group arbitration scores and thresholds for age, queueing, fixed priority, urgency, and quantized priority tiers.
- Per-CID urgency-mask bits for GMI and IO read/write paths.
- SDP arbitration state, read-only VC flags, error/halt signaling, response credits, tag reservations, VCC/VCD credit reservations, and request override/blocking controls.
- MMEA2 RAS and diagnostic state, including correctable/uncorrectable error status, ECC/parity/fed/poison information, EDC behavior, single-write DSM irritator data, error-injection selection/delay, fatal interrupt policy, and clock-gating override state.
- MMEA2 performance counter state and latency-sampling filter state.
- Link-manager and miscellaneous arbitration behavior such as early write return, relative priority participation, dynamic mode thresholds, reconnect/idle timing, and chip-select switching preferences.

The central invariant is exact pairing between every visible field's mask and shift. Many fields share regular encodings, but callers must use the matching register/field pair rather than reusing a visually similar macro from another MMEA instance or read/write path.

## Dependencies And Integration Points

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this header and `mmhub_1_8_0_offset.h`, making the pair the MMHUB 1.8.0 register-address and bitfield contract.
- `mmhub_v1_8.c` has RAS register lists that reference `regMMEA2_CE_ERR_STATUS_LO/HI`, `regMMEA3_CE_ERR_STATUS_LO/HI`, `regMMEA2_UE_ERR_STATUS_LO/HI`, and `regMMEA3_UE_ERR_STATUS_LO/HI`. The MMEA2 field macros for CE/UE status are in this chunk; the MMEA3 CE/UE field macros are outside this line range.
- Generic AMDGPU/SOC15 register helpers such as `SOC15_REG_ENTRY`, `SOC15_REG_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and field set/get helpers depend on the generated naming convention.
- Runtime users outside this header handle MMIO access, VM/MMHUB setup, RAS collection, performance counter programming, and any hardware initialization that consumes MMEA arbitration or credit fields.
- The file is generated hardware-description data. Its practical source of truth is the ASIC register database, not hand-maintained local logic.

## Risks And Invariants

- Numeric fidelity is critical. A changed mask or shift can silently corrupt hardware programming while leaving C compilation intact.
- Boundary truncation affects analysis and validation: `MMEA2_IO_WR_PRI_URGENCY_MASKING` is incomplete at the beginning, and `MMEA3_LATENCY_SAMPLING` is incomplete at the end.
- Repeated register families are easy to confuse. DRAM, GMI, and IO blocks reuse similar field layouts; read and write paths often mirror each other; MMEA2 and MMEA3 names are also structurally similar.
- Generated names ending in `MASK_MASK` are not typos. Parsers or migration tools that normalize duplicated suffixes can break legitimate field names.
- Some fields are status/control bits with side effects in consumers, such as `CLEAR_ERROR_STATUS`, `CLEAR`, `CLEAR_ALL`, error-injection enables, request-block controls, and clock-gating overrides. The header does not express side effects; callers must know them from hardware documentation and driver logic.
- Full-width and high-bit masks such as counter fields and `DISTRIBUTE_POOL` must be preserved with correct integer width and suffixes.
- The visible MMEA2 diagnostics and error controls are RAS-sensitive. Misinterpreting `ERR_INFO_VALID_FLAG`, `STATUS_VALID_FLAG`, ECC/parity/fed counts, memory IDs, or poison flags can cause incorrect fault reporting or clearing.
- Address-block comments are metadata only. They help group generated registers but do not define C symbols.

## Unresolved Cross-Chunk References

- Lines before 14074 contain the missing `MMEA2_IO_WR_PRI_URGENCY_MASKING` shifts and earlier CID masks.
- Lines after 16398 contain the `MMEA3_LATENCY_SAMPLING` masks and subsequent MMEA3 performance counter/error/diagnostic register definitions.
- MMEA3 CE/UE error-status fields referenced by `mmhub_v1_8.c` are not visible in this chunk.
- Register addresses and base indices are in `mmhub_1_8_0_offset.h`, not in this shift/mask header.
- Runtime behavior for VM setup, RAS handling, performance counter use, clock-gating, and arbitration programming is implemented in driver C files outside this generated header.
- Field semantics beyond symbolic names, including legal values and side effects, require the hardware register specification or generated source database.


### chunk_e725d8f2bb13_0008 lines 16399-18719

# Chunk Research: chunk_e725d8f2bb13_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 16399-18719

## Scope

This chunk is a generated AMD MMHUB 1.8.0 register shift/mask header slice. It contains preprocessor field metadata only: 2,191 `#define` lines, with 1,090 `__SHIFT` constants and 1,101 `_MASK` constants. There are no C functions, structs, enums, declarations, or executable statements in this range.

The range starts in the middle of `MMEA3_LATENCY_SAMPLING`: the `__SHIFT` definitions for that register are above the chunk, while this chunk begins with the masks. It then covers the tail of the MMEA3 register-field block and a large portion of the `aid_mmhub_ea_mmeadec4` / MMEA4 block. The range ends in the middle of `MMEA4_MISC2`, after the `BLOCK_REQUESTS` mask and before the remaining throttle/status masks.

## APIs And Data Defined

- The public surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values provide the least-significant bit position for a field; `_MASK` values provide the already-positioned 32-bit field mask.
- These macros are field-layout metadata, not MMIO addresses. They depend on matching register offset macros from `mmhub_1_8_0_offset.h`, such as `regMMEA3_*` and `regMMEA4_*`.
- The MMEA3 portion covers latency-sampling masks, perf counters, uncorrectable and correctable error status registers, DSM/error-injection controls, clock-gating/test controls, EDC mode, error status, miscellaneous arbitration throttles, and always-on link-manager fields.
- The MMEA4 portion begins at `// addressBlock: aid_mmhub_ea_mmeadec4` and covers DRAM, GMI, and IO arbitration/client mapping registers; priority age, fixed priority, urgency, urgency masking, and quantization registers; SDP arbitration/priority/credit/reserve/request controls; miscellaneous routing and latency-sampling controls; perf counters; uncorrectable error status; DSM controls; clock-gating/test controls; EDC mode; error status; and the start of `MMEA4_MISC2`.
- Repeated register families use a consistent field pattern across read/write and DRAM/GMI/IO variants: `CLI2GRP_MAP*`, `GRP2VC_MAP`, `*_LAZY`, `*_CAM_CNTL`, page/group burst, priority age/queue/fixed/urgency, urgency masking, and priority quantization.

## Control Flow

There is no runtime control flow in this header chunk. The constants influence runtime behavior only after inclusion by driver code:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes `mmhub_1_8_0_offset.h` and this `mmhub_1_8_0_sh_mask.h` header.
2. Register helper macros such as `SOC15_REG_FIELD(...)`, `AMDGPU_RAS_REG_ENTRY(...)`, and MMIO read/write helpers combine register offsets with matching shift/mask metadata.
3. Runtime paths in the MMHUB driver program or inspect hardware fields for VM setup, arbitration behavior, error status, RAS handling, clock gating, and diagnostic/performance controls.
4. This chunk's constants do not branch, call code, or allocate state; they only determine which hardware bits are read, modified, cleared, or reported by consumers.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- Consumers use these constants to mutate or inspect MMEA3/MMEA4 hardware state inside MMHUB.
- DRAM/GMI/IO arbitration fields define client-to-group mappings, group-to-VC mappings, laziness thresholds, CAM behavior, burst limits, priority age/queue/fixed/urgency settings, urgency masking per client/group, and priority quantum values.
- SDP fields define arbitration weights/final selection, per-target priority, credit counts, tag/VCC/VCD reserves, command limits, and request throttling or blocking behavior.
- Error-related fields expose UE/CE status validity, address validity, memory IDs, ECC/parity flags, error info, UE/FED counters, SDP response statuses, fatal/error interrupt controls, busy-on-error behavior, FUE flags, and clear/status bits.
- DSM and DSM2 fields configure memory error irritator data, single-write behavior, error injection enables, injection delay selection, and a shared injection delay field for DRAM, GMI, IO, return-tag, and MAM memories.
- Clock/test fields under `CGTT_CLK_CTRL`, `EDC_MODE`, `ERR_STATUS`, `MISC`, `MISC2`, `MISC_AON`, latency sampling, and perf-counter registers control or report clock gating, EDC behavior, sampler selection, perf-counter selection/modes/triggers, request blocking, throttles, and link-manager hysteresis.

## Dependencies

- Direct source dependency: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this file and the matching `mmhub_1_8_0_offset.h`.
- Address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h` supplies `regMMEA3_*` and `regMMEA4_*` offsets and base indices for the register names in this chunk.
- RAS paths in `mmhub_v1_8.c` reference MMEA3 and MMEA4 UE/CE status register pairs; this chunk contains MMEA3 UE/CE field definitions and MMEA4 UE field definitions, while MMEA4 CE field definitions continue after this chunk.
- Runtime register access depends on AMDGPU/SOC15 helpers that expect the generated naming convention to match exactly between register offsets, shifts, and masks.
- Semantic dependencies not present in the chunk include the ASIC register database/specification, legal field encodings, reset values, write-one-clear behavior, and side effects of error injection or request blocking fields.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently read or update the wrong hardware bit while still compiling.
- Shift/mask pairs must remain aligned by register and field name. This chunk has boundary splits: `MMEA3_LATENCY_SAMPLING` shifts are in the previous chunk, and several `MMEA4_MISC2` masks are in the next chunk.
- The repeated MMEA3/MMEA4 and DRAM/GMI/IO register shapes are vulnerable to generation or copy drift; names may look correct while pointing at the wrong bit positions.
- Status and clear/control bits share registers in several places, especially error status, DSM injection, SDP request control, and `MISC2` request blocking. Consumers must preserve unrelated fields and respect any write-one-clear semantics.
- Error injection and DSM controls are high-risk hardware test knobs. Incorrect masks could inject errors into the wrong memory path or fail to gate injection timing correctly.
- Arbitration and priority fields affect memory-hub scheduling behavior. Incorrect masks can cause performance regressions, starvation, wrong virtual-channel mapping, or blocked/throttled traffic.
- Wide masks such as full 32-bit counters and dense urgency-masking fields are expected in generated register headers and should not be treated as suspicious solely because they cover many bits.

## Unresolved Cross-Chunk References

- Lines before 16399 contain the `MMEA3_LATENCY_SAMPLING` comment and all its `__SHIFT` definitions, plus earlier `MMEA3_MISC` fields.
- Lines after 18719 contain the remaining `MMEA4_MISC2` masks for `REQUESTS_BLOCKED`, DRAM/GMI read/write throttles, and then `MMEA4_CE_ERR_STATUS_*`, `MMEA4_MISC_AON`, and later MMEA4 fields.
- This chunk cannot prove that every visible field has a matching offset macro; full validation requires cross-checking `mmhub_1_8_0_offset.h`.
- The exact meaning of field encodings, reset values, side effects, and legal programming sequences requires AMD ASIC documentation or the generator inputs outside this chunk.
- Consumers outside `mmhub_v1_8.c` may reach these macros through broader generated-header inclusion patterns or shared SOC15 helper macros; this chunk alone does not identify every transitive use.


### chunk_727f9cfdaf5c_0009 lines 18720-21070

# Chunk Research: chunk_727f9cfdaf5c_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 18720-21070

## Scope

This chunk is a generated AMDGPU MMHUB 1.8.0 shift/mask header slice. It defines C preprocessor constants for register fields, using the established `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. It contains no functions, structs, enums, inline helpers, include directives, or executable statements.

The range begins in the tail of the `MMEA4_MISC2` field masks, completes visible `MMEA4` status/control fields, then covers the `aid_mmhub_pctldec0` PCTL power-control block. It continues through L1 TLB status/performance counter fields, ATC L2 and VM L2 control/fault/ECC fields, VM context control fields for contexts 0-15, VM context-disable bits, and the start of VM invalidate-engine semaphore/request fields. The range ends at the first field of `VM_INVALIDATE_ENG5_REQ`, so that register's remaining fields are outside this chunk.

## APIs And Data Defined

- Public API surface is entirely macro data: 2,184 `#define` lines across 148 visible register prefixes.
- Each register field normally has two macros: a `__SHIFT` constant giving the bit position and a `_MASK` constant giving the packed bit mask.
- The macros are intended for token-pasting and register-update helper code in AMDGPU. Consumers combine these masks/shifts with matching register-offset macros from `mmhub_1_8_0_offset.h`.
- `MMEA4_CE_ERR_STATUS_LO` and `MMEA4_CE_ERR_STATUS_HI` define correctable-error status fields: validity flags, address bits, memory ID, ECC/poison indicators, error info, and CE count.
- `MMEA4_MISC_AON` exposes always-on link-manager part-ack hysteresis and deassert mode fields.
- `PCTL0_CTRL` defines the main MMHUB power-control fields: power-gating enable, deep-sleep mode, idle thresholds, protection-fault ignore, EA0-EA5 SDP part/full acknowledge overrides, and RSMU read timer controls.
- `PCTL0_MMHUB_DEEPSLEEP_*`, `PCTL0_PG_IGNORE_DEEPSLEEP*`, and repeated `PCTL0_SLICE{0..4}_CFG_*` registers define per-domain/per-slice deep-sleep, ignore, allow, and DAGB busy controls. These use highly regular `DS0` through `DS16` bit layouts, plus `DS_ATHUB` and `DS_CANE` in override registers.
- `PCTL0_UTCL2_MISC` and `PCTL0_SLICE{0..4}_MISC` define register-engine start pointers, critical-register locks, tile idle thresholds, memory light-sleep enable, forced PGFSM completion, deep-sleep disconnect SDP, update-trigger execution, and read timer enables.
- `MC_VM_MX_L1_TLB{0..7}_STATUS` expose L1 TLB busy and parity-error status bits.
- `MC_VM_MX_L1_PERFCOUNTER{0..3}_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI` define L1 performance counter selection, enable/clear, trigger, counter, and compare-value fields.
- `ATC_L2_*` macros define ATC L2 translation request sizing, cache invalidation mode, host/client request options, cache data readback fields, fragment sizes, ATS credits, status bits, clock/memory power controls, DSM index/control fields for 4K/32K/2M entries, and group real-time class bits.
- `VM_L2_*` macros define VM L2 cache enablement, fragment processing, endian swap, cache split/effective sizes, invalidation controls, bank select, forced misses, busy/parity status, dummy-page fault address/control, protection-fault policy/status/default address registers, identity aperture/physical offset fields, active transaction limits, reserved client IDs, parity injection/check controls, clock-gating controls, ECC index/control/status, and UTCL2 EDC mode/configuration.
- `VM_CONTEXT{0..15}_CNTL` repeat the same field layout for all 16 VM contexts: context enable, page-table depth/block size, retry handling, and interrupt/default routing for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `VM_CONTEXTS_DISABLE` provides one disable bit for each VM context 0-15.
- `VM_INVALIDATE_ENG{0..17}_SEM` provide one semaphore bit per invalidate engine.
- `VM_INVALIDATE_ENG{0..4}_REQ` are complete in this chunk and share a common request layout: per-VMID invalidate request bits, flush type, invalidate L2 PTEs/PDE0/PDE1/PDE2, invalidate L1 PTEs, clear protection-fault status address, and log request. `VM_INVALIDATE_ENG5_REQ` starts but is incomplete in this chunk.

## Control Flow

There is no runtime control flow in the chunk itself. It is compile-time metadata.

The consuming control flow is indirect:

1. AMDGPU MMHUB code includes this header together with the matching offset header for MMHUB 1.8.0.
2. Driver code selects a register and field symbol through macros or register-table entries.
3. Register helper macros use `*_MASK` and `__SHIFT` constants to compose, extract, or update bitfields in MMIO register values.
4. The resulting MMIO reads/writes affect MMHUB power management, translation-cache behavior, VM context protection policy, fault reporting, ECC handling, and TLB invalidation.

Repeated register families are a key control-flow signal for consumers. PCTL slice registers, VM context controls, L1 TLB status registers, performance counters, and invalidate-engine request/semaphore registers all expose instance-specific macro names with identical or near-identical field layouts. Register-table builders can depend on that regularity, but this header does not implement the loops.

## State And Data Effects

- The header has no mutable software state and performs no reads or writes.
- Its constants describe hardware state bit positions for MMHUB registers.
- PCTL fields can influence hardware power-gating and deep-sleep state for MMHUB, UTCL2, slices, ATHUB, CANE, and EA SDP acknowledge paths.
- L1 TLB and ATC/VM L2 fields describe translation-cache status, invalidation, cache sizing, fragment handling, and fault-routing state.
- Fault-related fields describe both policy state and latched diagnostic state: dummy-page fault controls, VM L2 protection fault status/address/default address, context-level interrupt/default policy, client ID routing, VMID/VF/VFID, UCE/FED indicators, and clear bits.
- ECC/EDC fields describe memory error injection, counters, status flags, forced SEC-on-DED behavior, FUE/FED propagation/gating, bypass mode, and EDC disable/write-disable controls.
- VM invalidate fields describe synchronization and request state for invalidate engines, including VMID masks and cache/TLB invalidation scopes.

## Dependencies

- This file is a generated register field companion to MMHUB offset/base headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`.
- Consumers depend on common AMDGPU register macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related MMIO read/write/update helpers that expect the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming pattern.
- Runtime users are expected under the AMDGPU MMHUB/GMC/VM code paths for ASICs using MMHUB 1.8.0. This chunk alone does not identify all call sites.
- Hardware semantics are external to this file. The generated constants must match the ASIC register database used to produce the offset and shift/mask headers.
- Adjacent chunks define earlier MMEA4 fields before line 18720 and the remaining invalidate-engine request/status fields after line 21070.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong shift or mask can silently corrupt a register update even when the code still compiles.
- Shift/mask pairs must remain consistent: masks should cover the bit range implied by their corresponding shifts, and consumers rely on the exact field name stem matching between the two macros.
- Token-pasting consumers require stable names. Renaming, reordering suffixes, or changing instance numbers can break builds or redirect field updates to the wrong macro.
- Repeated layouts are easy to copy incorrectly. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_INVALIDATE_ENG0_REQ` through later engines, and `PCTL0_SLICE0_*` through `PCTL0_SLICE4_*` should remain structurally aligned unless the ASIC register spec intentionally diverges.
- Some fields are high-risk operational controls: protection-fault default/interrupt enables, crash-on-fault bits, active page migration/retry controls, ECC injection controls, EDC bypass/disable controls, power-gating overrides, and invalidation request bits.
- The chunk starts in the middle of the `MMEA4_MISC2` register and ends in the middle of `VM_INVALIDATE_ENG5_REQ`; standalone validation over this line range will see incomplete register families by design.
- Because this is generated preprocessor data, formatting churn can be dangerous if it obscures generated provenance or changes macro spellings without changing compiler-visible syntax.

## Unresolved Cross-Chunk References

- Lines before 18720 contain the beginning of `MMEA4_MISC2`, including its earlier shifts and masks.
- Lines after 21070 contain the rest of `VM_INVALIDATE_ENG5_REQ` and likely additional invalidate-engine request/status fields for the remaining engines.
- The matching offset header is outside this chunk, so absolute register offsets and base index selection cannot be verified here.
- The driver code that programs MMHUB 1.8.0 registers is outside this chunk; this report infers consumer behavior from the standard AMDGPU generated-register macro contract.
- The authoritative ASIC register source used to generate this header is not present in the chunk, so reserved fields, undocumented bit encodings, and hardware side effects require cross-checking against generated source data or vendor documentation.


### chunk_dd7fb2dd355a_0010 lines 21071-22628

# Chunk Research: chunk_dd7fb2dd355a_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 21071-22628

## Scope

This chunk is the tail of the generated MMHUB 1.8.0 shift/mask header. It exports C preprocessor constants for MMHUB register fields: every register field generally has a `__SHIFT` constant and a matching `__MASK` constant. There are no functions, structs, runtime branches, or executable statements in the chunk; the API is compile-time register metadata consumed by AMDGPU register accessor helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

## API Surface

The chunk begins in the middle of the VM invalidate request table. It completes `VM_INVALIDATE_ENG5_REQ` and defines complete request field layouts for engines 6 through 17. Each request register uses a 16-bit `PER_VMID_INVALIDATE_REQ` field plus control bits for `FLUSH_TYPE`, invalidating L2 PTEs and PDE0/PDE1/PDE2, invalidating L1 PTEs, clearing protection-fault status address, and `LOG_REQUEST`.

It then defines per-engine invalidation acknowledgment and address-range fields for engines 0 through 17:

- `VM_INVALIDATE_ENG*_ACK` has `PER_VMID_INVALIDATE_ACK`.
- `VM_INVALIDATE_ENG*_ADDR_RANGE_LO32` has `ADDR_RANGE_LO32` plus `INVALIDATE_ADDR_RANGE`.
- `VM_INVALIDATE_ENG*_ADDR_RANGE_HI32` has `ADDR_RANGE_HI32`.

The chunk defines VM context page-table address fields for contexts 0 through 15:

- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_LO32` and `_HI32` expose `PAGE_DIRECTORY_ENTRY_LO32` / `PAGE_DIRECTORY_ENTRY_HI32`.
- `VM_CONTEXT*_PAGE_TABLE_START_ADDR_LO32` and `_HI32` expose logical start-page fields.
- `VM_CONTEXT*_PAGE_TABLE_END_ADDR_LO32` and `_HI32` expose logical end-page fields.

The `aid_mmhub_utcl2_vmsharedpfdec` block exposes shared physical-function VM aperture and routing controls, including northbridge MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM fields, FB offset, default system aperture physical page number, steering, shared virtualization reset, memory light-sleep timing, cacheable DRAM aperture start/end/control, local HBM aperture start/end/lock, UTCL2 clock-gating timing/overrides, XGMI LFB region/size, and host mapping mode.

The `aid_mmhub_utcl2_vmsharedvcdec` block defines virtual-client aperture fields: FB location base/top, AGP top/bottom/base, system aperture low/high logical addresses, and `MC_VM_MX_L1_TLB_CNTL` fields used to enable the L1 TLB, set system access mode, control unmapped aperture behavior, enable advanced driver model behavior, set ECO bits, memory type, and ATC.

The `aid_mmhub_utcl2_vmsharedhvdec` block defines hypervisor/SR-IOV-oriented VM controls:

- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, each carrying VF FB size and offset halves.
- `VM_IOMMU_MMIO_CNTRL_1`, `VM_IOMMU_CONTROL_REGISTER`, and `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`.
- Four MARC base, relocation, and length register pairs, where low halves are page-aligned from bit 12 and relocation low halves also carry enable/read-only bits.
- `VM_PCIE_ATS_CNTL` plus `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, mainly exposing ATC enable and, for PF, STU.
- `MC_SHARED_ACTIVE_FCN_ID` and `MC_VM_XGMI_GPUIOV_ENABLE`, exposing VF/PF function identity and per-VF/PF XGMI GPUIOV enable bits.

The performance-counter blocks define repeated low/high result and configuration formats:

- `ATC_L2_PERFCOUNTER_*`: two ATC L2 configurable counters, result low/high fields, result select, start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- `MC_VM_L2_PERFCOUNTER*`: eight VM L2 configurable counters with the same `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` shape, plus result-control and result low/high registers.
- `L2TLB_PERFCOUNTER*`: four L2TLB configurable counters with the same counter-control pattern and result registers.

The `aid_mmhub_utcl2_l2tlbdec` block also defines `L2TLB_TLB0_STATUS` and UTC GPUVA/VMID translation-assist request/response registers. The request carries address, VMID, VFID/VF, GPA mode, requested permissions, client ID, and request bit. The response carries address, permissions, fragment size, snoop/SPA/IO/PTE TMZ/NO_PTE, memory type, MEMLOG, LLC allocation hint, NACK, and ACK.

The final `aid_mmhub_mm_cane_mmcanedec` block defines MM_CANE clock-gating override and error-status fields, including SDPM/SDPS response status bits, clear/busy/fatal/interrupt flags, and corrected/uncorrected error status low/high fields with validity, address, memory ID, ECC/parity, error info, counters, and poison/FED markers.

## Control Flow

There is no local control flow. Runtime control flow enters through C files that include this header and use the macros as field descriptors. In `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, observed users include:

- `mmhub_v1_8_get_fb_location`, which reads `regMC_VM_FB_LOCATION_BASE` and `regMC_VM_FB_LOCATION_TOP`, masks with `MC_VM_FB_LOCATION_BASE__FB_BASE_MASK` and `MC_VM_FB_LOCATION_TOP__FB_TOP_MASK`, and shifts the page fields into byte addresses.
- `mmhub_v1_8_setup_vm_pt_regs`, which writes VM context page-table base low/high registers using context address spacing derived from adjacent register offsets.
- GART/system aperture setup code that writes AGP, FB, system aperture, default aperture, and `MC_VM_MX_L1_TLB_CNTL` fields.
- `mmhub_v1_8_program_invalidation`, which programs all 18 invalidation address ranges using engine address-range register spacing.
- `mmhub_v1_8_init`, which records the base invalidation request/ack registers and computes context, engine, and address-range distances from register offsets.
- MMHUB RAS tables that include `regMM_CANE_CE_ERR_STATUS_LO/HI` and `regMM_CANE_UE_ERR_STATUS_LO/HI`.

Display code also references several same-named MMHUB register fields through generated display register tables, especially context0 page-table base/start/end and system aperture/default address registers.

## State Model

The state described by these macros is hardware state in MMHUB registers. Important state groups visible in this chunk are:

- VM invalidation state: per-engine request bits, acknowledgment bits, and optional address-range windows.
- VM page-table state: 16 VM contexts with base, start, and end page-table range registers.
- Aperture state: FB, AGP, system aperture, cacheable DRAM, local HBM, XGMI LFB, and host-mapping ranges.
- Virtualization state: VF FB size/offset, active function identity, VF/PF reset bits, ATS/ATC enable bits, IOMMU/MARC controls, and XGMI GPUIOV enable bits.
- Performance-monitoring state: counter configuration, result selection, trigger controls, low/high counter values, and compare values.
- Translation-assist state: request/response handshaking for translating GPU virtual addresses under a VMID/VFID context.
- RAS/error state: MM_CANE corrected/uncorrected error capture, counters, memory IDs, and error clearing/interrupt control.

Because the header only provides bit positions and masks, it does not define reset values, legal enumerations, access permissions, ordering requirements, or side effects. Those semantics come from hardware documentation and call sites.

## Dependencies

This chunk depends on the rest of the generated MMHUB register package:

- `mmhub_1_8_0_offset.h` supplies the `reg*` register addresses that pair with these field masks.
- Earlier lines in this same header define related field masks for `VM_CONTEXT*_CNTL`, `VM_L2_*`, protection-fault, and invalidate engines 0 through the beginning of engine 5.
- The common AMDGPU register macros require the naming convention `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` to compute field updates.

Primary live consumer observed in this subset is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which directly includes this header. RAS helpers and display register abstraction code indirectly rely on the generated register names and masks remaining synchronized with offset headers and SOC-specific register tables.

## Risks

The highest risk is silent hardware misprogramming if a mask or shift is wrong. These constants drive page-table base programming, system aperture routing, invalidation requests, ATS/ATC enablement, and error reporting; a one-bit drift can corrupt address translation, leave stale TLB entries, break SR-IOV isolation, or hide RAS errors.

Generated repetition is another risk. Many register families are indexed by distance calculations in driver code, for example context address distance and invalidate-engine distance in `mmhub_v1_8_init`. If offsets and masks are regenerated inconsistently, looped programming can target the wrong register even when individual macro names compile.

Several fields are partial physical/logical addresses with implied granularity, commonly 24-bit page fields or low halves shifted from bit 12. Call sites must apply the same address unit assumptions as the hardware. Mixing byte addresses, page numbers, or shifted high/low halves would be difficult to catch at compile time.

The chunk ends at the file `#endif`. Any accidental edit near the end of the generated header can affect include-guard closure and break every C file that includes this MMHUB register definition.

## Unresolved Cross-Chunk References

The `VM_INVALIDATE_ENG5_REQ` definition starts before this chunk; this range only contains its trailing fields and masks. Engines 0 through 4 and the beginning of engine 5 must be read from the previous chunk for a complete invalidate request family audit.

The actual register addresses are not in this file chunk. Pairing these masks with hardware locations requires `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`.

The behavioral meaning of values such as `FLUSH_TYPE`, `PERF_MODE`, `START_TRIGGER`, `STOP_TRIGGER`, `SYSTEM_ACCESS_MODE`, `MTYPE`, `GPA`, `NACK`, and `STU` is not enumerated here. Those value domains must be resolved from hardware documentation, enum headers, or driver call sites.

The direct runtime invalidation request construction is not visible in this chunk. `mmhub_v1_8.c` records base request and ack register offsets, but the generic VM flush machinery that writes request fields likely lives outside this source file.

Only MM_CANE CE/UE status register addresses are visibly consumed by `mmhub_v1_8.c` RAS tables. Decoding of the individual MM_CANE error-status fields, counter semantics, and clear behavior is handled elsewhere or by common RAS code and is not fully inferable from this chunk alone.

