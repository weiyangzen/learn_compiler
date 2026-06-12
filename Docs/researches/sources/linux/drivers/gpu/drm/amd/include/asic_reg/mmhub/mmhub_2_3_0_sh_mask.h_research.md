# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_08b0c497f408_0001: lines 1-2340
- chunk_4967f073a833_0002: lines 2341-4721
- chunk_51c7304cd235_0003: lines 4722-7199
- chunk_d77c2b496af6_0004: lines 7200-9718
- chunk_610903ded7b6_0005: lines 9719-10331

## Synthesized Findings

### chunk_08b0c497f408_0001 lines 1-2340

# Chunk Research: chunk_08b0c497f408_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 1-2340

## Scope

This chunk is the opening slice of the generated MMHUB 2.3.0 shader/register bitfield mask header. It contains the license block, the start of the include guard `_mmhub_2_3_0_SH_MASK_HEADER`, and the beginning of the `mmhub_dagbdec` address block.

The range defines 2,185 preprocessor constants across 132 visible register headings. There are no functions, structs, enums, inline helpers, executable statements, or local variables. The macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit position, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these definitions with register address constants from `mmhub_2_3_0_offset.h`.

## APIs And Data Defined

The chunk exports compile-time field metadata for MMHUB DAGB decoder read and write path registers:

- Read client arbitration entries `DAGB0_RDCLI0` through `DAGB0_RDCLI30`. Each client block has the same fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side global and GMI controls: `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, and `DAGB0_RD_ADDR_DAGB`. These expose SCLK/bandwidth windows, IO level selection, shared VC count, GMI credit/burst/timer fields, DAGB enable bits, jump-ahead control, self-init control, `WHOAMI`, and read jump mode.
- Read-side per-output and per-client burst/timer tables: `DAGB0_RD_OUTPUT_DAGB_MAX_BURST`, `DAGB0_RD_OUTPUT_DAGB_LAZY_TIMER`, and `DAGB0_RD_ADDR_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`. These pack eight 4-bit VC or client fields per register, covering VC0-VC7 and client0-client31.
- Read-side clock gating controls: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, and `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`. These share `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and several `LS_OVERRIDE*` fields.
- Read-side VC and credit/status registers: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, `DAGB0_RD_RDRET_CREDIT_CNTL`, `DAGB0_RD_RDRET_CREDIT_CNTL2`, and six `DAGB0_RDCLI_*_PENDING` status registers.
- Write client arbitration entries `DAGB0_WRCLI0` through `DAGB0_WRCLI30`, with the same client field layout as the read-client blocks.
- Write-side global, GMI, DAGB, clock-gating, address DAGB, data DAGB, VC, miscellaneous, and TLB credit metadata: `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_OUTPUT_DAGB_*`, `DAGB0_WR_*_CGTT_CLK_CTRL`, `DAGB0_WR_ADDR_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`, `DAGB0_WR_DATA_DAGB`, `DAGB0_WR_DATA_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL`, `DAGB0_WR_CNTL_MISC`, and the complete `DAGB0_WR_TLB_CREDIT` block.

Several register families are intentionally repetitive. The `RDCLI` and `WRCLI` families expose 31 numbered client slots in this chunk, while burst and lazy-timer tables pack client ranges 0-7, 8-15, 16-23, and 24-31 into numbered registers. The repeated spelling and suffixes are part of the API because token-pasting register helpers and generated tables depend on exact macro names.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor only publishes constants; it does not branch, call, allocate, or access memory.

Typical consumer flow is indirect:

1. MMHUB 2.3.0 implementation code includes `mmhub_2_3_0_offset.h` for register addresses and this `mmhub_2_3_0_sh_mask.h` header for field metadata.
2. Driver code uses common AMDGPU bitfield helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions to assemble 32-bit register values.
3. The assembled values are written to MMIO registers, or readback values are decoded with the same masks and shifts.

The semantics represented by this chunk are DAGB arbitration and credit programming rather than software algorithm control: selecting virtual channels, enabling TLB credit checks, setting urgency thresholds, bandwidth limits, outstanding request limits, credit pools, per-client burst/timer values, and low-power clock-gating override behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable MMHUB hardware state:

- `DAGB0_RDCLI*` and `DAGB0_WRCLI*` fields describe per-client arbitration policy, bandwidth throttling, urgency, TLB-credit checking, and OSD limiter configuration.
- `DAGB0_RD_CNTL` and `DAGB0_WR_CNTL` describe global DAGB read/write scheduler parameters such as SCLK frequency encoding, bandwidth windows, IO level override, and shared virtual-channel count.
- `DAGB0_*_GMI_CNTL`, `*_VC*_CNTL`, `*_TLB_CREDIT`, and `*_CNTL_MISC` describe credit accounting for storage, EA, IO, TLBs, return paths, and virtual channels.
- `DAGB0_*_DAGB_MAX_BURST*` and `DAGB0_*_DAGB_LAZY_TIMER*` describe packed per-VC or per-client tuning tables.
- `DAGB0_*_CGTT_CLK_CTRL` fields describe clock-gating timing and override state for DAGB, L1TLB, and ATCVM read/write subblocks.
- `DAGB0_RDCLI_*_PENDING` status masks describe full-width pending/busy status bitmaps for different read-client pipeline stages.

If a value in this chunk is wrong, the failure is not local memory corruption in this header. The practical effect is misprogrammed hardware state in consumers, which can surface as memory-hub stalls, unfair arbitration, incorrect throttling, broken clock-gating behavior, or invalid status decoding.

## Dependencies

- Direct MMHUB 2.3.0 C consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`; both include `mmhub/mmhub_2_3_0_offset.h` and `mmhub/mmhub_2_3_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h` supplies the matching register address constants. This chunk only supplies field shifts and masks, so absolute MMIO addresses cannot be derived here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h` is the sibling default-value header for this generated register set.
- Common AMDGPU register access macros are external dependencies. They expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names and often construct those names with token pasting.
- The values are ASIC-specific contract data. Similar DAGB register families exist in other `mmhub_*_sh_mask.h` headers, but those files are separate hardware maps and are not interchangeable with MMHUB 2.3.0.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can silently set, clear, or preserve the wrong hardware bits.
- Macro names are ABI-like for driver source. Renaming a register or field macro can break token-pasting consumers even if the numeric value remains unchanged.
- Repeated client and VC families must stay aligned by suffix. Copy/paste drift among `DAGB0_RDCLI*`, `DAGB0_WRCLI*`, `DAGB0_*_VC*_CNTL`, and client-range burst/timer tables would compile but target the wrong client or virtual channel.
- Packed 4-bit table registers rely on exact nibble placement from bit 0 through bit 31. Consumers must not assume a scalar field when a register actually holds eight client or VC fields.
- Several status fields use full-width `0xFFFFFFFFL` masks. Consumers should treat those as bitmaps, not narrow enumerations.
- Manual edits to this generated-style header risk divergence from the hardware register database, the matching offset header, and sibling generation headers.
- The include guard opens in this chunk but does not close here; chunk-local parsers must account for the rest of the header.

## Unresolved Cross-Chunk References

- The chunk ends immediately after completing `DAGB0_WR_TLB_CREDIT`; line 2341 starts the next register, `DAGB0_WR_DATA_CREDIT`, which is outside this requested range.
- Later chunks are needed for write data credit registers, write pending/status registers, later DAGB/MMHUB blocks, MMVM invalidation registers, MML2TLB registers, and the closing `#endif`.
- Register offsets, reset/default values, and base-index metadata are outside this chunk in `mmhub_2_3_0_offset.h` and `mmhub_2_3_0_default.h`.
- Actual programming paths that choose concrete field values are outside this header, primarily in MMHUB/DC implementation code and shared AMDGPU register helper layers.


### chunk_4967f073a833_0002 lines 2341-4721

# Chunk Research: chunk_4967f073a833_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 2341-4721

## Scope

This chunk is a data-only slice of the generated AMD MMHUB 2.3 register shift/mask header. It defines bit positions and already-shifted masks for the tail of the `mmhub_dagbdec` address block and the beginning of `mmhub_mmea_mmeadec0`.

The requested range contains no functions, structs, enums, inline helpers, executable statements, include directives, register offsets, defaults, or include-guard boundaries. It contains 2,167 visible `#define` lines: 1,082 `__SHIFT` macros and 1,085 `_MASK` macros. The count mismatch is caused by chunk boundaries: this range starts in the middle of `DAGB0_WR_TLB_CREDIT` and ends immediately after the first `MMEA0_PERFCOUNTER_LO` shift macro.

## APIs And Data Defined

- The exposed API is a macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the bit offset for a field in a 32-bit MMHUB register.
- `_MASK` macros encode the field mask in final register position, usually with an `L` suffix.
- The visible register prefixes are `DAGB0_*` and `MMEA0_*`.
- There are 244 `DAGB0_*` macro definitions and 1,923 `MMEA0_*` macro definitions in this range.

Major visible register groups:

- `DAGB0_WR_TLB_CREDIT` tail and write-side credit controls: data credits, miscellaneous write credits, OSD credits, data FIFO credits, and atomic FIFO credits.
- `DAGB0_WRCLI_*` pending/status and snoop override controls: ASK/GO/global-send/TLB/OARB/OSD/DBUS busy masks plus GPU snoop override and override-value masks.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: DAGB delay/client/position fields, EA virtual-channel remaps, bandwidth timing fields, urgency controls, clock-gating disable flags, parity enable, swap control, and read-return FIFO credit fields.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: full-register busy/full status masks.
- `DAGB0_PERFCOUNTER_*`: low/high counter fields, three performance counter configuration registers, and result-control fields for counter enable, clear, select, mode, and compare handling.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE9`: full-register reserved-field masks.
- `MMEA0_DRAM_*` client/group, group-to-VC, lazy, CAM, page-burst, priority-age, priority-queueing, fixed-priority, urgency, and quantum registers for DRAM read/write arbitration.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*`: normalized base/limit/offset address fields, hole and non-power-of-two channel configuration, bank and misc decode controls, address hash selection, harvest controls, base/mask/config/select/column/rank-map fields for address decoders 0 and 1, secondary chip-select variants, global controls, GECC harvest adjustments, and masking.
- `MMEA0_IO_*`: IO read/write client-to-group maps, combine-flush thresholds, group burst controls, priority-age/queueing/fixed/urgency controls, large urgency masking tables, and quantum registers.
- `MMEA0_SDP_*`: SDP arbitration controls for DRAM/final arbiters, DRAM and IO priority nibbles, tag/response credits, tag reserves, virtual-channel credit reserves, and request-control overrides.
- `MMEA0_MISC` and `MMEA0_LATENCY_SAMPLING`: relative arbitration priority flags, early write-return enables, link-manager timing controls, command-stream favoritism and switching controls, and sampler filters for DRAM/GMI/IO, read/write/atomic classes, and VC selection.
- `MMEA0_PERFCOUNTER_LO`: only `COUNTER_LO__SHIFT` appears in this chunk; the matching mask and subsequent MMEA0 performance counter definitions continue after the requested range.

## Control Flow

There is no direct runtime control flow in this header slice. It contributes compile-time constants consumed by AMDGPU MMHUB and display code through register helper macros.

The usual consuming flow is:

1. A MMHUB 2.3 consumer includes `mmhub_2_3_0_offset.h`, `mmhub_2_3_0_sh_mask.h`, and often `mmhub_2_3_0_default.h`.
2. Runtime code uses register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related SOC15 macros.
3. The offset header supplies register addresses such as `mmDAGB0_CNTL_MISC2`; this chunk supplies the field masks and shifts for those register names.
4. The helper macros paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers, then generate read/modify/write values or decode register fields.

The visible constants affect control flow indirectly. For example, `mmhub_v2_3_update_medium_grain_clock_gating()` sets or clears `DAGB0_CNTL_MISC2__DISABLE_*_CG_MASK` bits, and `mmhub_v2_3_get_clockgating()` branches on the same masks when reporting `AMD_CG_SUPPORT_MC_MGCG`.

## State And Data Effects

- The chunk defines no mutable software state and performs no reads or writes by itself.
- Its constants describe hardware-visible MMHUB state for DAGB and MMEA address decode/arbitration blocks.
- Consumer writes can alter MMHUB write credits, OSD and FIFO credit partitioning, snoop override state, DAGB virtual-channel remapping, bandwidth timing, urgency and clock-gating controls, MMEA address normalization/decode, DRAM/IO group mapping, VC mapping, arbitration policy, SDP credits, and latency sampler selection.
- Consumer reads can observe pending/busy vectors, FIFO empty/full state, credit-full status, performance counter values, DRAM/IO/MMEA arbitration state encoded in status-like fields, and sampler/performance-counter outputs.
- Many fields are packed nibbles, bytes, or fixed-width repeated lanes. Others are full-register masks such as `0xFFFFFFFFL`, and high-bit flags use masks such as `0x80000000L`.
- Masks are pre-shifted. Callers using these macros must not treat `_MASK` values as unshifted widths.

## Dependencies

- Direct include consumers found in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h`. It supplies `mmDAGB0_*` and `mmMMEA0_*` register offsets for the field names in this chunk.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h`; consumers may combine defaults with these field masks during initialization.
- Register helper conventions are required: `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_ENTRY`, `RREG32_SOC15`, and `WREG32_SOC15` rely on exact macro spelling and the split between offset, default, and shift/mask headers.
- The semantics depend on MMHUB hardware blocks, especially DAGB credit/clock-gating paths and MMEA DRAM/IO/GMI address decode, arbitration, SDP, and performance-monitoring paths.
- Neighboring generated MMHUB headers for other ASIC generations contain similar names, but this file is the MMHUB 2.3 contract used by the Vangogh/Yellow Carp-era code paths represented by `mmhub_v2_3.c` and `dcn31_resource.c`.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. A wrong bit shift or mask silently misprograms MMIO while still compiling.
- Macro spelling is part of the API. Register name, field name, double-underscore separators, and suffixes must remain exact for token-pasting helper macros.
- Shift and mask pairs must agree. A shift at bit `0x1f` must pair with `0x80000000L`; packed fields must occupy exactly the documented width.
- Repeated fields must stay structurally consistent across read/write, DRAM/IO, decoder 0/decoder 1, chip-select pairs, and VC lanes. Copying a `RD` field into a `WR` block, or decoder 0 into decoder 1, can target the wrong hardware behavior.
- Clock-gating masks in `DAGB0_CNTL_MISC2` are actively used by `mmhub_v2_3.c`; mistakes there can invert power-management behavior or report wrong clock-gating capability.
- Address decode and normalization fields are high risk because they define physical memory/channel/chip-select mapping. Bad values can route memory traffic incorrectly or break harvested-channel layouts.
- Arbitration, priority, credit, and latency-sampling fields are performance-sensitive. Numeric mistakes may look like QoS, starvation, timeout, or bandwidth regressions rather than obvious build failures.
- This header does not encode access type, reset value, write-one-to-clear behavior, legal enum values, or sequencing requirements. Those must come from hardware documentation, defaults, or runtime code.
- Manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 2341 contain the start of `DAGB0_WR_TLB_CREDIT`, including its register comment and the `TLB0` through `TLB3` shift definitions. This chunk begins at `TLB4__SHIFT`, so the full register block spans the previous chunk and this one.
- Lines before this range also contain the include guard, license, top-level `mmhub_dagbdec` start, DAGB read-side clients, read-side credits, write clients, and `DAGB0_WR_CNTL_MISC`.
- Lines after 4721 contain the `MMEA0_PERFCOUNTER_LO__COUNTER_LO_MASK` definition plus `MMEA0_PERFCOUNTER_HI`, `MMEA0_PERFCOUNTER*_CFG`, later MMEA0 error/EDC/DSM/clock-control registers, the rest of the file, and the closing include guard.
- The `mmhub_mmea_mmeadec0` address block starts inside this chunk at line 2627; its later registers continue in following chunks.
- Absolute register offsets and base indices are outside this chunk in `mmhub_2_3_0_offset.h`.
- Runtime policies for when to program DAGB credits, MMEA address decode, arbitration, and SDP fields live in AMDGPU/DC source files, not in this generated shift/mask slice.


### chunk_51c7304cd235_0003 lines 4722-7199

# Chunk Research: chunk_51c7304cd235_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 4722-7199

## Scope

This chunk is a middle slice of the generated AMD MMHUB 2.3.0 register field mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, include directives, conditionals, or executable statements are visible in this range.

The API pattern is the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field low bit and `REGISTER__FIELD_MASK` gives the packed mask. These constants are meant to be paired with the matching MMHUB register offset header and AMDGPU register helpers such as token-pasted field setters/getters.

## APIs And Data Defined

The chunk exports bitfield metadata for several MMHUB blocks.

`MMEA0` fields continue from the previous chunk and cover performance counters, error-detection/correction, data scrambling or DSM controls, clock gating, error status, priority override, address decode selection, and always-on link manager fields. The notable groups are:

- `MMEA0_PERFCOUNTER_LO/HI`, `MMEA0_PERFCOUNTER0_CFG`, `MMEA0_PERFCOUNTER1_CFG`, and `MMEA0_PERFCOUNTER_RSLT_CNTL`, with event selection, mode, enable, clear, start/stop trigger, and saturation-control fields.
- `MMEA0_EDC_CNT`, `MMEA0_EDC_CNT2`, and `MMEA0_EDC_CNT3`, which expose compact 2-bit counters for SEC/DED/SED events across DRAM read/write, IO read/write, GMI read/write, tag, command, data, page, and MAM memories.
- `MMEA0_DSM_CNTL`, `MMEA0_DSM_CNTLA`, `MMEA0_DSM_CNTLB`, `MMEA0_DSM_CNTL2`, `MMEA0_DSM_CNTL2A`, and `MMEA0_DSM_CNTL2B`, which define per-memory DSM irritator data, single-write enables, read enables, ECC data selection, and write-enable fields.
- `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_ERR_STATUS`, `MMEA0_MISC2`, `MMEA0_ADDRDEC_SELECT`, `MMEA0_SDP_PRIORITY_OVERRIDE`, and `MMEA0_MISC_AON`.

The `mmhub_pctldec` address block starts at line 5135. It defines power-control and register-save metadata:

- `PCTL_CTRL`, deep-sleep control registers, and ignore/override registers for `DS0` through `DS16`, `DS_ATHUB`, and `ALLIPS`.
- Slice-level controls for two slices: DAGB read/write busy configs, deep-sleep allow masks, misc controls, register-engine execute/index/data registers, and save/exclude ranges.
- UTCL2, slice0, and slice1 save-range/exclusion registers, each using 16-bit base/limit or exclusion subfields.
- `PCTL_STATUS`, `PCTL_PERFCOUNTER*`, and generic reserved-register field layouts.

The L1 TLB and L1 performance blocks define:

- `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS`, each with `BUSY` and `FOUND_PARITY_ERRORS`.
- `MMMC_VM_MX_L1_PERFCOUNTER0_CFG` through `3_CFG`, result control, and low/high counter fields.

The `mmhub_l1tlb_mmvmtlspfdec` block defines TLS0 prefetch and address-window controls:

- `MMMC_VM_MX_L1_TLS0_CNTL` and `MMMC_VM_MX_L1_TLS0_CNTL0` through `CNTL37`. Each numbered entry has a `REQ_STREAM_ID`, `EN`, and `PREFETCH_DONE` field.
- `MMMC_VM_MX_L1_TLS0_START_ADDR0` through `37` and `END_ADDR0` through `37`, split into `LO32` and `HI32` macros with 32-bit low and 4-bit high address fragments.
- TLS0 invalidate-stream and pending-bit registers, protection fault status/address registers, and IOMMU fault status/GVADDR fields.
- `MMVM_L2_SAW_*` controls for L2 cache behavior, invalidation, SAW context0 page-table setup, context disable masks, and pipe busy status.

The `mmhub_mmutcl2_mmatcl2dec` block defines MM ATC L2 controls and status fields: cache enable/endian/tag/LRU controls, invalidate controls, cache-data access fields, cache sizing/force-miss controls, status/parity fields, clock and memory light-sleep controls, and SDP port clock-enable handshakes.

The `mmhub_mmutcl2_mmvml2pfdec` block begins at line 7079 and defines the start of MMVM L2 controls: L2 cache setup, invalidation, cache sizing/update modes, status/parity fields, dummy page fault address/control, invalidate throttling, and the first part of `MMVM_L2_PROTECTION_FAULT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map ordering by address block and register name.

Consumer control flow is indirect:

1. MMHUB driver code includes the matching offset and mask headers.
2. Callers use the visible `*_SHIFT` and `*_MASK` macros with register access helpers to construct or decode 32-bit MMIO values.
3. Hardware side effects occur when those constructed values are written to MMHUB registers, not when this header is compiled.

Several visible fields imply required consumer sequencing even though the sequence is not implemented here. Examples include waiting on `BUSY` or `PREFETCH_DONE` status bits, using `CLEAR_*` bits before allowing subsequent fault-address updates, pairing invalidation request/pending fields, and avoiding power/deep-sleep transitions while register-engine or L2/TLB status bits report active work.

## State And Data Effects

This chunk has no local mutable state. It does not read memory, write memory, touch MMIO, take locks, or allocate resources.

The constants describe mutable hardware state in MMHUB:

- Performance-counter state for MMEA0, PCTL, and L1 can be selected, enabled, cleared, started, stopped, and read through low/high counter fields.
- Error state includes EDC counters, parity flags, fault status fields, fatal/non-fatal status controls, and crash/interrupt enable fields.
- Power and clock state includes PCTL deep-sleep masks and overrides, clock-gating delays/overrides, memory light-sleep setup/hold fields, and request-blocking/status bits.
- Address-translation state includes L1 TLB busy/parity status, TLS0 stream prefetch windows, L2 cache and PDE/PTE cache controls, SAW context0 page-table base/start/end values, context disable masks, and invalidate controls.
- Priority and routing state includes SDP priority override entries, IO read/write priority, address decode channel selection, GMI/DRAM GECC enables, and SDP port clock-enable/receive fields.

Errors in these constants would not corrupt local software memory in this file, but they can silently misprogram hardware registers in consumers.

## Dependencies

- The matching offset header for this generated mask header supplies register addresses and base indices. This chunk only supplies field layout metadata.
- AMDGPU MMHUB, GFXHUB, VM, reset, power-management, and diagnostics code can depend on these macro names through helper macros that paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The file is generated ASIC contract data for MMHUB 2.3.0. Similar macro families exist for other MMHUB generations, but the numeric masks and fields in this chunk should be treated as hardware-specific.
- The repeated instance families are part of the public macro surface: `DS0`-`DS16`, slice0/slice1, TLB0-TLB7, perfcounter0-3, TLS0 stream slots 0-37, and address-window start/end pairs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can set, clear, or preserve the wrong MMIO field while compiling cleanly.
- Macro spelling is an API. Renaming a register or field macro can break token-pasting helpers or generated tables even when the numeric value is unchanged.
- Repeated blocks must stay instance-aligned. The TLS0 `CNTL`, `START_ADDR`, and `END_ADDR` families have 38 numbered slots; an off-by-one copy error would target the wrong stream prefetch window.
- Low/high address halves must be paired correctly. `LO32` fields carry 32-bit payloads and `HI32` fields carry 4-bit high fragments for TLS0, SAW context0 page tables, dummy page faults, and fault addresses.
- Status and control bits share some register families. Consumers must distinguish write-one/clear-style fields such as `CLEAR_*` from persistent enable/mode fields; the header does not encode access type.
- Some fields span large masks, including context-domain busy masks, context-disable masks, full 32-bit address/payload fields, and parity-info fields. Generic narrow-field assumptions are unsafe.
- Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of `MMEA0_PERFCOUNTER_LO`: line 4721 contains `MMEA0_PERFCOUNTER_LO__COUNTER_LO__SHIFT`, while line 4722 in this chunk contains only the matching mask.
- The earlier part of the `MMEA0` address block, including the block heading and latency-sampling fields immediately before `MMEA0_PERFCOUNTER_LO`, is outside this chunk.
- The chunk ends in the middle of `MMVM_L2_PROTECTION_FAULT_CNTL`. Lines after 7199 contain the remaining masks, including default protection-fault enables, `CLIENT_ID_NO_RETRY_FAULT_INTERRUPT_MASK`, `OTHER_CLIENT_ID_NO_RETRY_FAULT_INTERRUPT_MASK`, and crash-on-fault masks.
- The full file include guard, preceding MMHUB blocks, following MMHUB blocks, and final `#endif` are outside this chunk.
- Absolute MMIO offsets, base indices, reset values, access permissions, and register programming sequences are not present in this mask header slice and must be resolved from adjacent generated headers and consuming driver code.


### chunk_d77c2b496af6_0004 lines 7200-9718

# Chunk Research: chunk_d77c2b496af6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 7200-9718

## Scope

This chunk is a generated AMD MMHUB 2.3.0 mask/shift header segment. It contains only preprocessor constants for MMHUB/MMVM register bitfields: `...__SHIFT` values and `..._MASK` values grouped by register-name comments and address-block comments. There are no functions, structs, enums, includes, executable statements, or local control branches in this range.

The chunk starts in the middle of `MMVM_L2_PROTECTION_FAULT_CNTL`, after that register's shift definitions and first two mask definitions, and ends in the middle of `MMVM_INVALIDATE_ENG6_REQ`, before the final masks for that register. The requested slice contains 2,103 `#define` lines: 1,046 shift definitions and 1,057 mask definitions.

## APIs And Definitions

The API surface is the set of macro names consumed by AMDGPU and display register helpers. These macros are paired with offset macros from `mmhub_2_3_0_offset.h`; callers pass a register name and field name to helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, which expand to the corresponding `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.

Major visible register families include:

- L2 protection-fault controls and status: the tail of `MMVM_L2_PROTECTION_FAULT_CNTL`, `MMVM_L2_PROTECTION_FAULT_CNTL2`, MM-specific no-retry interrupt masks, `MMVM_L2_PROTECTION_FAULT_STATUS`, fault logical address registers, default physical address registers, and identity aperture/physical-offset fields.
- L2 control and cache policy registers: `MMVM_L2_CNTL4`, MM group real-time-class bits for groups 0-31, reserved-client bank-selection registers, cache parity control, IH log control/busy status, clock-gating controls, GCR controls, and PTE cache dump control/read fields.
- VM context control registers: `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`, each defining enable, page-table depth/block size, retry permissions, fault interrupt/default behavior, destination IDs, and execution-protection/default-rights fields.
- Per-PF/VF fragment-size controls: global `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `MMVM_L2_CONTEXT0_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` through context 15.
- MM VM L2 and UTCL2 performance-counter configuration and result registers: `MMMC_VM_L2_PERFCOUNTER[0-7]_CFG`, `MMUTCL2_PERFCOUNTER[0-3]_CFG`, result controls, and low/high result words.
- Shared hypervisor-visible VM state: `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, IOMMU MMIO/control fields, MARC base/relocation/length registers, and per-VF PCIe ATS controls.
- Shared PF/VC VM aperture and memory state: northbridge MMIO aperture fields, top-of-DRAM, frame-buffer offset and system aperture defaults, memory power and steering fields, cacheable/local-HBM ranges, active function ID, harvest bypass groups, frame-buffer/AGP/system aperture locations, and MX L1 TLB controls.
- ATC L2 performance-counter config/result fields.
- Page-table address registers for contexts 0-15: base, start, end, and reserve low/high fields.
- Invalidation-engine registers: complete field definitions for engines 0-5 and the beginning of engine 6, including semaphores, request fields, acknowledgements, address-range low/high fields, and reserve registers.

## Control Flow

There is no runtime control flow in this header chunk. Control impact is indirect through macro expansion in consumers:

1. MMHUB code includes `mmhub_2_3_0_offset.h` and this mask/shift header.
2. Register helper macros combine a symbolic register and field name into the visible `__SHIFT` and `_MASK` macros.
3. The helper masks, shifts, and merges bitfield values for MMIO writes or extracts fields from MMIO reads.
4. MMHUB setup code programs VM context state, fault handling, page-table ranges, L2 behavior, and invalidation requests using those expanded constants.

For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` uses `MMVM_INVALIDATE_ENG0_REQ` fields to build invalidation requests, `MMVM_L2_PROTECTION_FAULT_STATUS` fields to decode fault logs, and `MMVM_CONTEXT0/1_CNTL` fields to configure VM contexts. The same file derives register distances from offset macros while relying on this chunk for field layout.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes itself. Its constants define the compile-time bit layout for hardware state held in MMHUB registers.

State represented by these fields includes:

- Protection-fault policy: which fault types use default handling, which clients interrupt on retry/no-retry/PRT faults, whether subsequent fault-address updates are allowed, and whether faults may crash on retry/no-retry paths.
- Protection-fault reporting: more-faults, walker-error, permission-fault, mapping-error, client ID, read/write direction, atomic flag, VMID, VF bit, and VFID extraction.
- VM context configuration: enable bits, page-table depth/block size, range/PDE/valid/read/write/execute handling, dummy-page behavior, request retry permission, destination IDs, and context-specific invalidation/fault behavior.
- Page-table and aperture state: logical and physical page addresses, context page-table base/start/end values, system aperture limits/defaults, frame-buffer and AGP ranges, MARC windows, and HBM/cacheable ranges.
- SR-IOV/PF/VF state: per-VF frame-buffer size/offset, PCIe ATS controls for VF0-VF31, active function ID, and shared virtualization reset request bits.
- Cache, TLB, and invalidation state: L2 cache controls, cache fragment sizes, PTE cache dump fields, invalidation-engine semaphores/requests/acks, per-VMID invalidation masks, flush type, L2 PTE/PDE/L1 PTE invalidation bits, optional fault-address clear, request logging, and 4K-only invalidation.
- Observability state: L2/UTCL2/ATC performance-counter selection, result controls, low/high result reads, IH log status, parity status, and clock-gating busy/control fields.

## Dependencies

- Primary consumer in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`, which includes this header and the matching offset/default headers for MMHUB 2.3.0.
- Display-side consumer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which also includes `mmhub_2_3_0_offset.h` and this mask/shift header alongside DCN 3.1 register headers.
- Matching offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h`; this chunk supplies field positions, not MMIO register addresses.
- Matching defaults header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h`; default reset values or generated defaults are outside this chunk.
- Register helper infrastructure: AMDGPU helpers/macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
- VMHUB state code depends on adjacent offset constants such as `mmMMVM_CONTEXT1_CNTL - mmMMVM_CONTEXT0_CNTL` and `mmMMVM_INVALIDATE_ENG1_REQ - mmMMVM_INVALIDATE_ENG0_REQ` matching the repeated field layouts defined here.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit mask or shift error can make callers program the wrong field while still compiling cleanly.
- Register and field names are part of a token-pasting API. Renaming a macro, changing the double-underscore convention, or changing suffix spelling breaks `REG_SET_FIELD`/`REG_GET_FIELD` users.
- The chunk boundaries are not self-contained. Line 7200 starts after `MMVM_L2_PROTECTION_FAULT_CNTL` shift definitions and two mask definitions; line 9718 ends before the remaining `MMVM_INVALIDATE_ENG6_REQ` masks.
- Context registers 0-15 repeat the same field pattern. Consumers assume this regularity when applying VMID/context distances from the offset header; generated drift in one context could silently corrupt only one VMID's behavior.
- Invalidation engines repeat the same field pattern. MMHUB code computes engine register spacing from engine 0/1 offsets, so mask/shift mismatches in later engines would not be caught by the distance calculation.
- Some fields are wide bitmaps, not scalar booleans, such as client interrupt masks, per-VMID invalidation masks, per-group real-time-class masks, and per-VF controls. Treating them as single-bit flags would lose information.
- Several `*_RESERVE*` registers expose full-width `DUMMY` masks. These should remain generated placeholders unless hardware documentation says otherwise.
- Field names with similar wording encode different behavior, for example fault interrupt enables versus default fault-enable behavior, retry versus no-retry interrupt masks, and page-migration retry controls. Mechanical substitution across these names is risky.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `MMVM_L2_PROTECTION_FAULT_CNTL`, including the register comment, all shift definitions, and the masks for `CLEAR_PROTECTION_FAULT_STATUS_ADDR` and `ALLOW_SUBSEQUENT_PROTECTION_FAULT_STATUS_ADDR_UPDATES`.
- Next chunk: the remaining `MMVM_INVALIDATE_ENG6_REQ` masks for `INVALIDATE_L1_PTES`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, `LOG_REQUEST`, and `INVALIDATE_4K_PAGES_ONLY`, followed by engine 6 acknowledgement/address-range fields and later invalidation engines.
- The offset header is required to resolve actual MMIO addresses for every register named here.
- The default header and hardware-generated register database are required to verify reset values, reserved-bit policy, and whether every visible placeholder or alias is intentional.
- Runtime semantics such as ordering requirements for invalidation semaphores/acks, fault-clear timing, and performance-counter sampling are implemented in consumer code or hardware documentation, not in this macro-only chunk.


### chunk_610903ded7b6_0005 lines 9719-10331

# Chunk Research: chunk_610903ded7b6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 9719-10331

## Scope

This chunk is the final slice of the generated AMD MMHUB 2.3.0 shift/mask header. It contains C preprocessor constants for MMHUB register bitfields and closes the `_mmhub_2_3_0_SH_MASK_HEADER` include guard.

The range starts in the middle of `MMVM_INVALIDATE_ENG6_REQ`: lines 9719-9722 contain only the last four mask definitions for that request register. The matching `ENG6_REQ` comment and its shift definitions are immediately before this chunk. After that split start, the chunk defines complete field layouts for `MMVM_INVALIDATE_ENG6_ACK` through the remaining ENG6 address/reserve registers, complete TLB invalidation engine layouts for ENG7 through ENG17, and MML2TLB status/performance-counter field layouts. It ends with `#endif`.

There are no functions, structs, enums, typedefs, inline helpers, or executable statements in this line range. The public surface is 500 `#define` macros plus address-block and register-name comments.

## APIs And Data Defined

The macro API is a set of generated names shaped as:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for bit masks.

Visible invalidation-engine register families:

- `MMVM_INVALIDATE_ENG6_REQ` tail masks only: `INVALIDATE_L1_PTES`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, `LOG_REQUEST`, and `INVALIDATE_4K_PAGES_ONLY`.
- `MMVM_INVALIDATE_ENG6_ACK`, `ADDR_RANGE_LO32`, `ADDR_RANGE_HI32`, and `RESERVE0` through `RESERVE2`.
- Full repeated groups for `MMVM_INVALIDATE_ENG7` through `MMVM_INVALIDATE_ENG17`: `SEM`, `REQ`, `ACK`, `ADDR_RANGE_LO32`, `ADDR_RANGE_HI32`, and `RESERVE0` through `RESERVE2`.

The invalidation-engine bit layout is regular across ENG7-ENG17 and matches the complete ENG6 pieces visible across the chunk boundary:

- `SEM.SEMAPHORE`: bit 0, mask `0x00000001`.
- `REQ.PER_VMID_INVALIDATE_REQ`: bits 0-15, mask `0x0000FFFF`.
- `REQ.FLUSH_TYPE`: bits 16-18, mask `0x00070000`.
- `REQ.INVALIDATE_L2_PTES`: bit 19, mask `0x00080000`.
- `REQ.INVALIDATE_L2_PDE0`, `PDE1`, and `PDE2`: bits 20-22, masks `0x00100000`, `0x00200000`, and `0x00400000`.
- `REQ.INVALIDATE_L1_PTES`: bit 23, mask `0x00800000`.
- `REQ.CLEAR_PROTECTION_FAULT_STATUS_ADDR`: bit 24, mask `0x01000000`.
- `REQ.LOG_REQUEST`: bit 25, mask `0x02000000`.
- `REQ.INVALIDATE_4K_PAGES_ONLY`: bit 26, mask `0x04000000`.
- `ACK.PER_VMID_INVALIDATE_ACK`: bits 0-15, mask `0x0000FFFF`.
- `ACK.SEMAPHORE`: bit 16, mask `0x00010000`.
- `ADDR_RANGE_LO32.S_BIT`: bit 0, mask `0x00000001`.
- `ADDR_RANGE_LO32.LOGI_PAGE_ADDR_RANGE_LO31`: bits 1-31, mask `0xFFFFFFFE`.
- `ADDR_RANGE_HI32.LOGI_PAGE_ADDR_RANGE_HI5`: bits 0-4, mask `0x0000001F`.
- `RESERVE0`, `RESERVE1`, and `RESERVE2` expose `DUMMY` as a full 32-bit field, mask `0xFFFFFFFF`.

Visible MML2TLB blocks:

- `addressBlock: mmhub_mmutcl2_mml2tlbpfdec`
  - `MML2TLB_TLB0_STATUS.BUSY`: bit 0, mask `0x00000001`.
  - `MML2TLB_TLB0_STATUS.FOUND_PARITY_ERRORS`: bit 1, mask `0x00000002`.
- `addressBlock: mmhub_mmutcl2_mml2tlbpldec`
  - `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG` share `PERF_SEL` bits 0-7, `PERF_SEL_END` bits 8-15, `PERF_MODE` bits 24-27, `ENABLE` bit 28, and `CLEAR` bit 29.
  - `MML2TLB_PERFCOUNTER_RSLT_CNTL` defines counter selection bits 0-3, start trigger bits 8-15, stop trigger bits 16-23, `ENABLE_ANY` bit 24, `CLEAR_ALL` bit 25, and `STOP_ALL_ON_SATURATE` bit 26.
- `addressBlock: mmhub_mmutcl2_mml2tlbprdec`
  - `MML2TLB_PERFCOUNTER_LO.COUNTER_LO`: full 32-bit low counter word.
  - `MML2TLB_PERFCOUNTER_HI.COUNTER_HI`: bits 0-15.
  - `MML2TLB_PERFCOUNTER_HI.COMPARE_VALUE`: bits 16-31.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time bitfield metadata consumed by driver code through helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.

The relevant MMHUB 2.3 invalidation flow is outside this header:

1. `mmhub_v2_3_get_invalidate_req()` in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` builds a request value with `REG_SET_FIELD(req, MMVM_INVALIDATE_ENG0_REQ, ...)`.
2. `mmhub_v2_3_init()` stores the ENG0 semaphore/request/ack register offsets in `struct amdgpu_vmhub` and computes `hub->eng_distance` from ENG1 minus ENG0 request offsets.
3. Runtime invalidation users can address other engines by adding that computed distance rather than naming every ENGn field macro.
4. `mmhub_v2_3_program_invalidation()` loops over 18 engines and writes `0xffffffff` / `0x1f` to the address-range registers using `hub->eng_addr_distance`.

Because the field layout is identical across the engines visible here, the driver can use ENG0 field names to construct request words that are valid for ENG6-ENG17 as well. This chunk therefore participates in control flow indirectly by preserving the ASIC contract for those generated fields.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes.

Consumers use these constants to affect hardware state:

- Invalidation-engine semaphores and acknowledgements coordinate MMHUB TLB invalidation completion.
- Per-VMID request bits select which VMIDs are invalidated.
- Request flags select L2 PTE/PDE and L1 PTE invalidation behavior, optional protection-fault-address clearing, optional logging, and optional 4 KiB-only invalidation.
- Address-range fields bound range-based invalidation. In MMHUB 2.3 setup, all 18 engines are programmed to cover the full visible range by writing the LO field to all ones and HI field to `0x1f`.
- MML2TLB status bits expose busy and parity-error state.
- MML2TLB performance-counter config/result macros select events, trigger windows, enable/clear counters, stop on saturation, and read low/high counter words.

The paired generated offset header places `mmMMVM_INVALIDATE_ENG6_SEM` at offset `0x0a30` and `mmMMVM_INVALIDATE_ENG17_ADDR_RANGE_HI32` at `0x0a8c`, all with base index 1. It places `mmMML2TLB_TLB0_STATUS` at `0x0aa5`, perf counter config registers at `0x0ac0`-`0x0ac4`, and perf counter result registers at `0x0ac8`-`0x0ac9`. The paired default header gives `MMVM_INVALIDATE_ENG6_REQ` through `ENG17_REQ` default value `0x02f80000`; most visible semaphore, ack, range, reserve, status, and counter registers default to zero, except `mmMML2TLB_PERFCOUNTER_RSLT_CNTL_DEFAULT` at `0x04000000`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` includes both `mmhub/mmhub_2_3_0_offset.h` and this `mmhub/mmhub_2_3_0_sh_mask.h`.
- Field insertion/extraction depends on AMD register helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`; this header supplies the token-pasted `__SHIFT` and `_MASK` names those helpers require.
- Register address construction depends on `mmhub_2_3_0_offset.h`; this chunk only defines bit positions and masks, not MMIO offsets.
- Reset-value reasoning depends on `mmhub_2_3_0_default.h`; this chunk does not define hardware defaults.
- MMIO access depends on AMDGPU/SOC15 helpers such as `SOC15_REG_OFFSET`, `WREG32_SOC15_OFFSET`, and `RREG32_SOC15` in code outside this header.
- The generated MMHUB 2.3.0 register database is the implicit upstream source of truth; this header should be treated as generated hardware ABI data.

## Risks And Invariants

- Numeric bit positions and masks must remain exact. A one-bit shift error can invalidate the wrong VMID set, omit required L1/L2 invalidation, or poll the wrong acknowledgement bit.
- ENG7-ENG17 must remain layout-compatible with ENG0 and ENG1 because the MMHUB 2.3 driver constructs invalidate request values with ENG0 field names while register selection is handled by engine spacing.
- The line range starts mid-register. Any chunk-local parser that expects every visible mask to have a visible shift in the same chunk will falsely flag the ENG6 request tail.
- `ADDR_RANGE_HI32` exposes only `LOGI_PAGE_ADDR_RANGE_HI5` in this MMHUB version. Other MMHUB generations can use wider high-address fields, so cross-generation refactors must not blindly copy this mask.
- `RESERVE*__DUMMY_MASK 0xFFFFFFFF` names reserved registers as full-width dummy fields. Consumers should not infer ordinary writable semantics without hardware documentation.
- `MML2TLB_PERFCOUNTER_HI` combines a 16-bit counter high field and a 16-bit compare value in the same register. Read/modify/write code must preserve the half it is not targeting.
- The closing `#endif` belongs to the include guard opened near the top of the file, outside this chunk. The chunk is not a standalone compilable header slice.
- Macro names are part of the API. Token-pasting users require exact register and field spellings, including double underscores and suffixes.

## Unresolved Cross-Chunk References

- Lines before 9719 contain the opening include guard, address blocks, earlier MMHUB fields, ENG0-ENG5 definitions, `MMVM_INVALIDATE_ENG6_SEM`, and the first part of `MMVM_INVALIDATE_ENG6_REQ`.
- The offset/default pairing for this chunk lives in separate generated files: `mmhub_2_3_0_offset.h` and `mmhub_2_3_0_default.h`.
- Runtime invalidation locking, request submission, ack polling, and timeout behavior are in common AMDGPU VM hub code and `mmhub_v2_3.c`, not in this generated header.
- Actual meanings of `FLUSH_TYPE`, `LOG_REQUEST`, `INVALIDATE_4K_PAGES_ONLY`, perf event selector values, and trigger encodings are not enumerated in this chunk.
- Whether MML2TLB performance-counter registers are exposed through debugfs, tests, or diagnostics is not visible from this chunk alone.

