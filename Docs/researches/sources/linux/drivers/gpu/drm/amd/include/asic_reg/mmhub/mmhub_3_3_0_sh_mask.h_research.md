# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4f0720ae30a4_0001: lines 1-2364
- chunk_438f977a2bf2_0002: lines 2365-4744
- chunk_d67d2568c34f_0003: lines 4745-6722

## Synthesized Findings

### chunk_4f0720ae30a4_0001 lines 1-2364

# Chunk Research: chunk_4f0720ae30a4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 1-2364

## Scope

This chunk is the opening slice of the generated AMD MMHUB 3.3.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_3_3_0_SH_MASK_HEADER` include guard, declares the `mmhub_dagbdec` address block, and defines bit positions and masks for the first DAGB0 register families.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or local control flow. The visible definitions cover DAGB0 read clients, DAGB0 write clients, read/write arbitration and virtual-channel controls, address/data DAGB controls, clock-gating controls, TLB/data/fifo credits, pending/busy bitmaps, override registers, miscellaneous DAGB status/control bits, FIFO/fullness status, and the beginning of the performance counter block.

The chunk ends exactly after `DAGB0_PERFCOUNTER0_CFG__CLEAR_MASK`; the next line starts `DAGB0_PERFCOUNTER1_CFG`, so later performance-counter definitions are outside this report.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within lines 1-2364 there are 2,179 `#define` lines: 1 include-guard macro, 1,089 field-shift macros, and 1,089 field-mask macros.
- Read client registers `DAGB0_RDCLI0` through `DAGB0_RDCLI30` share a repeated shape: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side aggregate controls include `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, per-client address-DAGB max-burst/lazy-timer groups, `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, IO/GMI VC controls, read miscellaneous credit/control registers, TLB credits, read pending-status bitmaps, and read no-alloc override bitmaps.
- Write client registers `DAGB0_WRCLI0` through `DAGB0_WRCLI30` mirror the read-client field layout for virtual channel, TLB-credit checking, urgency thresholds, bandwidth limits, and OSD limits.
- Write-side aggregate controls include `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, write address-DAGB and data-DAGB max-burst/lazy-timer groups, write VC controls, write TLB/data/misc credits, write FIFO credit controls, write pending-status bitmaps, GPU snoop override bitmaps, and write no-alloc override bitmaps.
- Shared DAGB0 status/control definitions near the end cover delay injection (`DAGB0_DAGB_DLY`), bandwidth initialization (`DAGB0_CNTL_MISC`), busy overrides and parity/control bits (`DAGB0_CNTL_MISC2`), FIFO empty/full status, read/write credit-full status, `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, and `DAGB0_PERFCOUNTER0_CFG`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code at compile time through register access helpers and token-pasting field helpers.

The typical consuming flow is:

1. A source file includes `mmhub_3_3_0_offset.h` for register offsets and `mmhub_3_3_0_sh_mask.h` for field layout.
2. Code reads or builds a 32-bit register value with helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
3. The field helper expands the register and field tokens into the matching `__SHIFT` and `_MASK` constants from this header.
4. The resulting value is shifted, masked, and written to or decoded from MMIO state.

This chunk therefore influences control flow indirectly: incorrect field constants can cause later initialization, fault handling, arbitration setup, credit programming, clock-gating setup, or diagnostic reads to manipulate the wrong bits.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- Its constants describe bit layout for MMHUB DAGB0 hardware registers, so consumers can update subfields without clobbering unrelated bits.
- State affected by consumers includes DAGB0 read/write client virtual-channel routing, urgency thresholds, bandwidth limiters, OSD limits, priority override selection, DAGB enable/jump behavior, clock-gating and light-sleep controls, max-burst/lazy-timer policy, TLB/data/fifo credit allocation, pending/busy status interpretation, snoop/no-alloc override bitmaps, parity and busy override controls, FIFO fullness observation, and performance counter configuration.
- Many fields are single-bit enables or status flags, while others are packed multi-bit quantities. For example, the repeated client controls use packed 3-bit virtual-channel fields, 4-bit urgency thresholds, bandwidth fields, and high-bit OSD fields; pending/override registers expose full 32-bit bitmaps.
- The numeric suffixes in register names are part of the ABI-like macro surface. `RDCLI0` and `RDCLI30`, or `WR_ADDR_DAGB_MAX_BURST0` and `WR_ADDR_DAGB_MAX_BURST3`, are distinct generated register contracts even when their field shapes repeat.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c` directly includes this header along with `mmhub_3_3_0_offset.h`. That file uses MMHUB register field helpers for VM/GART setup, cache/TLB programming, invalidation requests, and fault-status decoding.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` also include the matching MMHUB 3.3.0 offset and shift/mask headers for display resource register tables.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h`; it supplies register addresses, while this file supplies field encodings.
- Register access depends on AMDGPU/SOC15 macro infrastructure such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related offset variants. Those helpers rely on exact macro spelling.
- Neighbor MMHUB generated headers such as `mmhub_3_0_1_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_1_0_sh_mask.h` contain closely related register layouts, but this header is the MMHUB 3.3.0 contract and should not be mechanically substituted without ASIC validation.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A one-bit error in either a shift or mask can silently program the wrong hardware field.
- Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro. The requested range preserves a balanced 1,089/1,089 pair count; future chunk-local validation should preserve that invariant.
- Repeated read/write client blocks are intentionally regular. Copy/paste or regeneration errors are risky because most macros compile even if a single client number, mask, or shift is wrong.
- The `L` suffix on masks is part of the generated style. Changing literal types can affect macro arithmetic on platforms or compiler modes where signedness/width matters.
- Full-width masks such as `0xFFFFFFFFL` represent 32-bit bitmaps. Treating them as scalar enables instead of per-client or per-status maps would lose information in consumers.
- Some controls are read-side only, write-side only, or have subtly different fields. For example, `DAGB0_RD_CNTL` includes `SHARE_VC_NUM`, while `DAGB0_WR_CNTL` instead has `UPDATE_FED` and `UPDATE_NACK`; read miscellaneous control exposes `UTCL2_VCI`, while write miscellaneous control exposes `HDP_CID`.
- The include guard opens in this chunk but closes later in the full file, so this slice is not a standalone compilable header.
- Manual edits are high-risk because consumers use token-pasting names rather than direct references to a central table. Renaming or reformatting macro identifiers can break builds even if numeric values are preserved.

## Unresolved Cross-Chunk References

- Lines after 2364 continue the same header with `DAGB0_PERFCOUNTER1_CFG`, `DAGB0_PERFCOUNTER2_CFG`, performance result controls, additional DAGB/SDP/MMVM/L1TLB/MMEA blocks, and the closing include guard.
- The matching offset definitions are outside this chunk, so absolute MMIO addresses and base-index behavior cannot be validated from this slice alone.
- The consuming register programming paths are outside this chunk. This report can identify field contracts but not which of the visible DAGB0 fields are actively programmed on every supported ASIC.
- Hardware reset values, legal value ranges beyond mask width, and side effects of fields such as busy overrides, clock-gating disables, parity checks, snoop overrides, and no-alloc overrides are not documented in this header.
- The generator or hardware register database that produced this file is not visible here, so repeated block regularity and any reserved gaps must be treated as generated ASIC data rather than inferred source logic.


### chunk_438f977a2bf2_0002 lines 2365-4744

# Chunk Research: chunk_438f977a2bf2_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 2365-4744

## Scope

This chunk is a generated AMDGPU MMHUB 3.3.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, storage, or executable control flow. The public API surface is the set of `#define` symbols following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these with matching register address definitions from sibling MMHUB headers and with AMDGPU register access helpers to pack, unpack, set, clear, and test hardware register fields.

The chunk begins inside the `DAGB0` group at `DAGB0_PERFCOUNTER1_CFG` and ends inside `MMVM_CONTEXT7_CNTL`, before the remaining context 7 fault masks and before later VM context/invalidation/system-aperture definitions.

## Register Families And APIs

### DAGB0 SDP, L1TLB, And Performance Fields

Lines 2365-2747 finish part of the `DAGB0` register family:

- `DAGB0_PERFCOUNTER1_CFG`, `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL` define performance counter event selection, event ranges, mode, enable, clear, start/stop triggers, global enable, global clear, and stop-on-saturate bits.
- `DAGB0_L1TLB_REG_RW` exposes write/read control bits for L1TLB register access plus a large reserved mask.
- `DAGB0_RESERVE1` through `DAGB0_RESERVE4` are full-width reserved words.
- `DAGB0_SDP_*` defines SDP read bandwidth limiting, priority override, read/write VC priority, client-to-VC mapping, enable, credits, tag/VC credit reservations, error status, request-control overrides, always-on link-manager settings, misc link/early write-return behavior, arbitration behavior, clock-gating/timing, and latency sampler selection.

State exposed here is mostly hardware configuration and status: queue credits, VC mapping, bandwidth throttles, request blocking, fatal/completion error controls, parity/data status flags, busy/error behavior, clock-gating delays, and sampled latency selector fields. The error/status macros are riskier than simple config fields because fields such as `CLEAR_ERROR_STATUS`, `BUSY_ON_ERROR`, interrupt-on-fatal controls, and `REQUESTS_BLOCKED` likely have write-to-clear or live-hardware side effects determined by the register spec and access path outside this file.

### PCTL Power Control And Save/Restore Fields

Lines 2748-3496 introduce `addressBlock: mmhub_pctldec` and define `PCTL_*` masks:

- `PCTL_CTRL` controls MMHUB power gating/deep-sleep behavior, timers, idle thresholds, RSMU/ZSC interactions, legacy mode, SDP disconnect, Z9 power transitions, SNR disable, and write-ack guard behavior.
- `PCTL_MMHUB_DEEPSLEEP_IB`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE_IB`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_IGNORE_DEEPSLEEP_IB` expose DS0-DS16, ATHUB, ALLIPS, and set/clear-style controls for deep-sleep and power-gating policy.
- `PCTL_SLICE{0,1}_CFG_DAGB_{WRBUSY,RDBUSY}` and `PCTL_SLICE{0,1}_CFG_DS_ALLOW(_IB)` define per-slice busy and deep-sleep allowance controls.
- `PCTL_UTCL2_MISC`, `PCTL_SLICE0_MISC`, and `PCTL_SLICE1_MISC` configure protection-fault halting, register-save behavior, shutdown handshakes, and busy/idle behavior.
- `PCTL_RENG_CTRL`, `PCTL_*_RENG_EXECUTE`, `PCTL_*_RENG_RAM_INDEX`, and `PCTL_*_RENG_RAM_DATA` expose register-engine command and RAM access fields.
- `PCTL_*_STCTRL_REGISTER_SAVE_RANGE{0..4}` and `PCTL_*_STCTRL_REGISTER_SAVE_EXCL_SET{0..1}` define base/limit and exclusion slots for state-controller save ranges for UTCL2 and both slices.
- `PCTL_STATUS` exposes config-done, interlock, fence request/ack, idle, PGFSM status, timeout count/clear, power state, and RENG RAM stale indicators.
- `PCTL_PERFCOUNTER_*` and `PCTL_RESERVED_{0..3}` provide PCTL counter access and generic reserved/debug bit packing.

These macros drive power-management state transitions rather than algorithmic control flow. The control flow lives in drivers that read status bits, write control bits, wait for fences/idle/stale bits, and possibly sequence register-engine commands. The risks are sequencing-sensitive: writing Z9, deep-sleep, register-save, timeout-clear, and fence-related fields without the expected driver ordering could hang MMHUB power transitions or lose context-save state.

### L1 TLB Status, Counters, And Fault Capture

Lines 3497-3648 cover L1 TLB decode blocks:

- `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS` expose per-L1-TLB `BUSY`, `FOUND_PARITY_ERRORS`, and `FOUND_APERTURE_FAULTS` bits.
- `MMMC_VM_MX_L1_PERFCOUNTER{0..3}_CFG`, `MMMC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MMMC_VM_MX_L1_PERFCOUNTER_LO`, and `MMMC_VM_MX_L1_PERFCOUNTER_HI` mirror the repeated performance counter API used elsewhere in this header.
- The `mmhub_l1tlb_mmvmtlspfdec` section defines `MMMC_VM_MX_L1_TLS0_CNTL` clear/update control bits, `MMMC_VM_MX_L1_TLS0_PROTECTION_FAULT_STATUS` fields for protection type, memory client ID, read/write direction, VMID, and atomic status, plus low/high logical page fault address registers.

The state represented here is live TLB activity, error detection, performance monitoring, and captured protection fault metadata. Cross-register sequencing is implied: software typically reads status/address fields, optionally allows subsequent fault updates, then clears fault status/address with the corresponding control bit.

### SAW L2 VM Control And Context 0

Lines 3649-3867 define a `MMVM_L2_SAW_*` family:

- `MMVM_L2_SAW_CNTL` through `MMVM_L2_SAW_CNTL4` configure L2 cache enablement, fragment processing, PTE/PDE endian swap modes, PDE0 cache behavior, LRU updates, default-page routing, queue size, fault classification, identity access mode, fragment size, cache tag/index behavior, invalidation, bank selection, associativity, effective sizes, force-miss controls, partition count, and VMC tap request attributes.
- `MMVM_L2_SAW_CONTEXT0_CNTL` defines context enable, page table depth/block size, and interrupt/default/save behavior for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `MMVM_L2_SAW_CONTEXT0_CNTL2` adds clear-on-invalidate, subsequent fault interrupt/update behavior, and wait-for-idle-on-invalidate bits.
- `MMVM_L2_SAW_CONTEXT0_PAGE_TABLE_*` defines physical base and logical start/end page-number fields.
- `MMVM_L2_SAW_CONTEXTS_DISABLE` exposes disable bits for contexts 0-15.
- `MMVM_L2_SAW_PIPES_BUSY*` exposes 64-bit-style low/high busy bitmaps for pipe groups.

This section is strongly tied to VM setup and teardown sequencing. Driver control flow outside this header must configure page table base/start/end, context fault handling, cache behavior, then invalidate or wait for idle as needed. Mispacked masks here can corrupt page table addressing, disable the wrong VM context, or miss required idle waits.

### ATC L2 Translation Cache

Lines 3868-4014 define `addressBlock: mmhub_mmutcl2_mmatcl2dec` and `MM_ATC_L2_*` fields:

- `MM_ATC_L2_CNTL`, `CNTL2`, `CNTL3`, `CNTL4`, and `CNTL5` configure translation read/write request counts, host translation request counts, address-mod dependency behavior, cache invalidation mode, default-page routing, fragment/RT fragment sizes, bank selection, VMID mode, LRU update by write, wildcard reference, ATS request credits, active transaction limits, and clock/repeater behavior.
- `MM_ATC_L2_CACHE_DATA0..2` expose cache dump/readback data fields including data-valid, entry-valid, cached attributes, virtual page address high/low, and physical page address.
- `MM_ATC_L2_MM_GROUP_RT_CLASSES` is a full 32-bit real-time-class bitmap/word.
- `MM_ATC_L2_STATUS` and `STATUS2` expose busy/no-outstanding-request state and non-fatal/fatal IFIFO parity error info.
- `MM_ATC_L2_MISC_CG`, `MEM_POWER_LS`, `CGTT_CLK_CTRL`, and `SDPPORT_CTRL` define clock/memory light-sleep timing, clock-gating controls, busy override, and SDP port clock-enable/received flags.

These masks are dependencies for ATS/ATC cache management code. The cache-data fields imply an index/control register outside this immediate block or elsewhere in the file; this chunk only provides the data field masks.

### Main MMVM L2 Control, Faults, Cache Debug, And Credit Safety

Lines 4015-4440 define `addressBlock: mmhub_mmutcl2_mmvml2pfdec`:

- `MMVM_L2_CNTL`, `CNTL2`, `CNTL3`, `CNTL4`, and `CNTL5` configure the main VM L2 cache: enablement, fragment processing, PTE/PDE endian mode, PDE0 behavior, LRU updates, default page routing, split/effective sizes, queue size, fault classification, identity mode, address mode, invalidation, bank selection, associativity, force-miss controls, VMC tap request attributes, small-fragment size, walker priority client ID, walker fetch no-alloc/MTYPE, and clock-gating overrides.
- `MMVM_L2_STATUS` reports busy, found faults/parity, outstanding page requests, PDE/PTE request counters, and a `REQUEST_IN_SERVICE` field.
- `MMVM_DUMMY_PAGE_FAULT_*` defines dummy-page fault enable/clear and captured logical address.
- `MMVM_INVALIDATE_CNTL` exposes invalidation request mode and interrupt behavior.
- `MMVM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, and `MM_CNTL4` define fault enable/interrupt/default/save policy, clear behavior, subsequent fault update/interrupt policy, wait-for-idle-on-invalidate, and protection-fault client group filters.
- `MMVM_L2_PROTECTION_FAULT_STATUS` records protection type, memory client ID, read/write/atomic status, VMID, context ID, and a more-faults indicator; paired address/default-address registers provide captured and default page addresses.
- Identity aperture and physical offset registers define context-identity logical ranges and physical offsets.
- `MMVM_L2_MM_GROUP_RT_CLASSES`, `MMVM_L2_BANK_SELECT_RESERVED_CID`, `MMVM_L2_BANK_SELECT_RESERVED_CID2`, `MMVM_L2_BANK_SELECT_MASKS`, `MMVM_L2_CACHE_PARITY_CNTL`, `MMVM_L2_GCR_CNTL`, `MMVM_L2_CGTT_*`, and `MMVM_L2_PTE_CACHE_DUMP_*` cover real-time class bitmaps, bank selection reservations, parity check/force controls, GCR client selection, clock-gating/busy behavior, and PTE cache dump selection/readback.
- `MMUTCL2_CREDIT_SAFETY_*` and `MMVML2_*_CREDIT_SAFETY_*` define 10-bit credit values plus update bits for return, invalidation request, IH fault interrupt, and walker fetch read-request paths.

This section has the highest fault-handling and cache-coherency sensitivity in the chunk. It is a constants-only dependency for VM invalidation, protection fault reporting, cache debug, parity injection/testing, and credit safety configuration. Fields named `CLEAR_*`, `INVALIDATE_*`, `WAIT_FOR_IDLE_*`, `FORCE_*`, and `UPDATE` should be treated as side-effecting when written through driver code.

### Per-VM Context Controls

Lines 4441-4744 introduce `addressBlock: mmhub_mmutcl2_mmvml2vcdec` and start the repeated `MMVM_CONTEXTn_CNTL` series:

- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT6_CNTL` are complete in this chunk.
- `MMVM_CONTEXT7_CNTL` begins in this chunk but is incomplete at the line boundary.

Each complete context control register exposes the same field layout: context enable, page table depth, page table block size, retry policy for permission/invalid page faults, retry policy for other faults, and interrupt/default behavior for range, dummy-page, PDE0, valid, read, write, and execute protection faults. The context controls are dependencies for VMID/context setup code and must remain consistent with corresponding context address/base registers and invalidation controls in other chunks.

## Control Flow

There is no executable control flow in this chunk. The implied runtime flows are hardware-driver sequences that:

- pack field values with `*_MASK` and `*_SHIFT`,
- write control registers,
- poll status/busy/fence/ack bits,
- read captured fault/cache/status fields,
- clear fault or error status fields,
- issue invalidations and wait for completion/idle through registers defined here and in adjacent chunks.

The repeated naming conventions make this file suitable for macro-based register programming, but no ordering, locking, polling timeout, or read-modify-write policy is encoded here.

## State And Side Effects

The macros expose several categories of hardware state:

- Configuration state: cache enablement, fragment size, page table depth, page table block size, endpoint/VC mapping, priority, bandwidth, power-gating, clock-gating, credit limits, transaction limits, parity enablement, and real-time class mapping.
- Live status state: busy flags, FIFO/credit state, MMHUB idle/fence status, power status, outstanding request counters, no-outstanding-AT-request status, parity/fault status, stale RENG RAM indicators, and pipe busy bitmaps.
- Captured fault state: L1 TLS0 fault status/address, dummy page fault address, L2 protection fault status/address, fault default address, client ID, VMID, context ID, RW/atomic flags, and more-faults indicators.
- Side-effect control state: clear status/address bits, invalidation bits, wait-for-idle controls, update bits for credit safety registers, force-miss/force-parity bits, Z9 power transition bits, and register-engine execute bits.

Because all state is represented as constants, correctness depends on downstream code using masks and shifts exactly and preserving unrelated bits during read-modify-write operations.

## Dependencies

This chunk depends on adjacent and sibling generated headers for the complete register interface:

- Register address/offset definitions for the same registers are not in this `_sh_mask.h` segment.
- Earlier lines define preceding `DAGB0` fields, including the start of the DAGB0 perfcounter series and likely FIFO/credit/status fields referenced by the continuation in this chunk.
- Later lines continue `MMVM_CONTEXT7_CNTL`, define additional `MMVM_CONTEXTn_CNTL` entries, and include invalidation engine and system aperture/TLB controls referenced by VM setup flows.
- AMDGPU driver code outside this header supplies register access helpers, bitfield helper macros, lock/ordering rules, polling loops, and hardware generation conditionals.

## Risks

- The chunk starts and ends mid-family. A per-file summary must merge with neighboring chunks to avoid treating `DAGB0` and `MMVM_CONTEXT7_CNTL` as complete families here.
- Many fields have side effects when written even though the header exposes them as plain masks. Clear, invalidate, force, update, power-transition, and register-engine execute bits need careful handling in callers.
- Repeated register layouts invite copy/paste or generated-code drift. Context 0-6 have identical layout in this chunk, while context 7 is truncated by the chunk boundary.
- Address fields split low/high page numbers. Callers must combine low/high masks with the correct address granularity and register offsets from other headers.
- Several reserved and debug-looking fields are exposed as masks. Downstream code should avoid writing reserved bits unless hardware programming docs explicitly require it.
- Performance counter result-control masks differ slightly by family, such as counter-select width, so consumers should not blindly reuse one family's mask for another.

## Unresolved Cross-Chunk References

- `DAGB0_PERFCOUNTER0_CFG`, DAGB0 FIFO/busy/credit status, and earlier DAGB0 control fields precede line 2365 and are needed for a complete DAGB0 description.
- Remaining `MMVM_CONTEXT7_CNTL` masks and subsequent context registers follow line 4744.
- VM invalidation engine semaphore/request/ack/address-range registers appear later in the file and are needed to fully understand `MMVM_INVALIDATE_CNTL` and wait-for-idle/clear-on-invalidate flows.
- System aperture, default address, and L1 TLB control registers appear later and are needed to complete VM address translation setup semantics.
- Register address definitions and driver call sites are outside this header; this chunk cannot determine which fields are read-only, write-only, write-one-to-clear, or reserved beyond their field names.


### chunk_d67d2568c34f_0003 lines 4745-6722

# Chunk Research: chunk_d67d2568c34f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 4745-6722

## Scope

This chunk is the final slice of the generated MMHUB 3.3.0 shift/mask header. It is data-only preprocessor content: no structs, enums, functions, inline helpers, or executable statements are defined here. The range starts in the middle of the `MMVM_CONTEXT7_CNTL` mask block, continues through the remaining VM context-control definitions, MMVM invalidation engine fields, per-context page-table address fields, MMHUB L2 and shared MMIO/aperture fields, ATC/L2TLB performance counter fields, IOMMU/ATS controls, GPUVA translation-assist request/response fields, and ends with the file's closing `#endif`.

The chunk contains 1,643 visible `#define` directives. Each macro exposes either a `__SHIFT` value or a bit `MASK` for use with AMD register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## APIs And Data Defined

- VM context control masks: the chunk begins with the tail of `MMVM_CONTEXT7_CNTL` masks, then defines complete `MMVM_CONTEXT8_CNTL` through `MMVM_CONTEXT15_CNTL` field layouts. Each context has `ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, `PAGE_TABLE_BLOCK_SIZE`, retry-policy bits, and interrupt/default enables for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- Context disable bitmap: `MMVM_CONTEXTS_DISABLE` defines one disable bit per context 0-15.
- Invalidation engine semaphores: `MMVM_INVALIDATE_ENG0_SEM` through `MMVM_INVALIDATE_ENG17_SEM` expose a single `SEMAPHORE` bit for each invalidate engine.
- Invalidation requests: `MMVM_INVALIDATE_ENG0_REQ` through `MMVM_INVALIDATE_ENG17_REQ` share the same request layout: 16-bit `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, protection-fault status-address clearing, and `INVALIDATE_4K_PAGES_ONLY`.
- Invalidation acknowledgements: `MMVM_INVALIDATE_ENG0_ACK` through `MMVM_INVALIDATE_ENG17_ACK` define a 16-bit per-VMID acknowledgement field and a semaphore bit.
- Invalidation address ranges: `MMVM_INVALIDATE_ENG0_ADDR_RANGE_LO32/HI32` through `ENG17` define the low `S_BIT`, low logical page address bits, and high logical page address bits used by range-scoped invalidations.
- Per-context page table addresses: context 0-15 base, start, and end address register pairs are defined. Base address LO/HI fields are full 32-bit page-directory-entry pieces; start/end LO fields are 32-bit logical page numbers and HI fields expose a 4-bit high logical page number.
- L2 PTE cache fragment sizing: `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `MMVM_L2_CONTEXT0...15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` expose small-fragment size, big-fragment size, and bank-select fields.
- MMHUB L2/MMUTCL2 performance counters: `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, their result-control registers, and counter low/high result registers define common `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, start/stop trigger, compare, and counter fields.
- Shared host/PF/VC MMIO and aperture registers: visible fields include PCIe ATS control, NB MMIO base/limit/control, DRAM top registers, framebuffer offset/location, system aperture default/low/high addresses, AGP aperture, L1 TLB control, memory power timing, local/cacheable system memory ranges, local FB ranges and lock, steering, virtual reset, clock-gating controls, active function ID, no-allocate controls, harvest bypass, and group return fault status.
- ATC L2 and L2TLB performance counters: `MM_ATC_L2_PERFCOUNTER*` and `MML2TLB_PERFCOUNTER*` define the same counter/config/result-control shape for ATC L2 and L2 TLB blocks.
- PSP/IOMMU/translation fields: `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`, `MMVM_IOMMU_CONTROL_REGISTER`, `MMVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, translation-fault default physical page controls, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`, `MM_ATC_L2_IOV_MODE_CNTL`, TLB status, TMZ control, and L2TLB credit-safety fields.

## Control Flow

There is no runtime control flow in this chunk. The control-flow effect is indirect through macro expansion in MMIO programming code:

1. A consumer includes `mmhub_3_3_0_offset.h` for register offsets and this file for shifts/masks.
2. The consumer builds a register value with helper macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)`, which depend on `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
3. The resulting value is written through SOC15 or display register helpers.
4. Reads use the corresponding masks and shifts through `REG_GET_FIELD`.

For example, `amdgpu/mmhub_v3_3.c` uses this header to construct `MMVM_INVALIDATE_ENG0_REQ`, program context page-table base/start/end registers, set `MMMC_VM_MX_L1_TLB_CNTL`, and decode MMHUB fault status in nearby code.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants define the compile-time bitfield contract for hardware MMIO registers.
- Runtime state affected by consumers includes MMHUB VM context enablement and fault policy, page-table base/start/end programming for VMIDs, TLB/cache invalidation sequencing, system and AGP apertures, framebuffer address windows, ATS/IOMMU and translation-bypass behavior, L1 TLB policy, clock/power controls, performance counters, translation-assist request/response state, and status reporting.
- Repeated register families encode hardware topology. Context number, invalidate engine number, counter number, and address-block prefix are part of the API and select a specific hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c` includes this header with `mmhub_3_3_0_offset.h` and uses the masks/shifts with `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include this header alongside their DCN offset/mask headers and MMHUB 3.3.0 offsets for display resource setup.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h`; this chunk supplies field positions, not register addresses.
- Register helper dependencies include AMD's `REG_SET_FIELD`/`REG_GET_FIELD` macros and SOC15/display MMIO helpers. Those helpers require exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` token names.
- Hardware semantics are tied to the generated MMHUB 3.3.0 register database; neighboring MMHUB versions expose similar names but cannot be assumed identical.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently set the wrong hardware bit while the C code still compiles.
- Shift/mask pairs must stay aligned. For example, invalidation request bits are repeatedly cloned across engines 0-17; one inconsistent engine can make only that engine's TLB invalidations wrong.
- Token-pasting consumers depend on exact macro spelling. Renaming a register or field macro is an ABI break for the local C preprocessor API.
- Repetition is intentional. Validators should treat repeated layouts across contexts, engines, and perf counters as generated structure, not duplication to refactor.
- The chunk starts mid-register block: `MMVM_CONTEXT7_CNTL` shifts and earlier masks are before line 4745, while this chunk only contains the final `MMVM_CONTEXT7_CNTL` protection-fault masks.
- `MMVM_INVALIDATE_ENG*_REQ` in this MMHUB 3.3.0 range defines PDE0/PDE1/PDE2 invalidation bits, but no visible PDE3 bit. Same-family code for other MMHUB revisions may differ, so cross-version copy/paste is risky.
- Several fields are security- or isolation-sensitive, including IOMMU enablement, host translation, translation bypass by VMID, VF/PF reset, pseudo IOV mode, and VM aperture controls.
- The file closes at line 6722. Any chunk-local parser must account for the include guard having opened in an earlier chunk.

## Unresolved Cross-Chunk References

- Lines before 4745 contain the header license, include guard, early address blocks, MMVM L2 control/fault fields, and the beginning of VM context control definitions through most of `MMVM_CONTEXT7_CNTL`.
- The matching offset header is outside this chunk, so absolute register locations for these fields are not visible here.
- Runtime behavior for page-table setup, invalidation, aperture programming, and display/MMHUB integration lives in consumer C files, especially `mmhub_v3_3.c` and DCN 3.5/3.5.1 resource code.
- Field value enumerations, legal ranges, reset values, and hardware sequencing requirements are not encoded by the mask header; they must be inferred from hardware docs, generated register sources, or consuming driver code.

