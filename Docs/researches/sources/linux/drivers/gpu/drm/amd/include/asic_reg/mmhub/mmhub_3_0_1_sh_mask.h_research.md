# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b54da12f673a_0001: lines 1-2367
- chunk_b39b7f023a2b_0002: lines 2368-4846
- chunk_81c23c90eec0_0003: lines 4847-7300
- chunk_2d1628061934_0004: lines 7301-7483

## Synthesized Findings

### chunk_b54da12f673a_0001 lines 1-2367

# Chunk Research: chunk_b54da12f673a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`
Line range: 1-2367

## Scope

This chunk is the opening slice of the generated AMD MMHUB 3.0.1 shift/mask header. It contains the AMD MIT-style license, opens the `_mmhub_3_0_1_SH_MASK_HEADER` include guard, and starts the `mmhub_dagbdec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. Its public surface is a generated set of bit-field `__SHIFT` and `_MASK` macros for DAGB0 decode, arbitration, credit, pending, clock-control, performance-counter, L1TLB, reserve, and SDP bandwidth/priority registers. The chunk ends mid-register at `DAGB0_SDP_PRIORITY_OVERRIDE`: only the first three shift macros for that register are visible in this range, while the rest of its shifts and all masks are in the next source chunk.

## APIs And Data Defined

- The visible API consists of 2,178 `#define` directives: one include-guard macro, 1,090 field shift macros, and 1,087 field mask macros.
- Macro names follow the generated AMD register-field pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers combine these with the matching `regREGISTER` offset macros from `mmhub_3_0_1_offset.h`.
- The range defines 163 visible register comment blocks under `mmhub_dagbdec`.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI29` define identical read-client field layouts: virtual channel, TLB-credit checking, high/low urgency thresholds, max/min bandwidth controls, OSD limiter enable, and maximum outstanding depth.
- Read-side global controls include `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, read clock-gating controls, L1TLB read clock controls, four read address max-burst/lazy-timer pairs, read VC controls `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, IO/GMI VC controls, read miscellaneous control, read TLB credits, and read-client pending-status registers.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI29` mirror the per-client write configuration shape visible on read clients: virtual channel, TLB-credit checking, urgency thresholds, bandwidth controls, OSD limiter controls, and maximum outstanding depth.
- Write-side global controls include `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write clock-gating controls, L1TLB write clock controls, four write address max-burst/lazy-timer pairs, write data DAGB controls and data max-burst/lazy-timer pairs, write VC controls `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, IO/GMI VC controls, write TLB/data/misc/fifo/atomic credits, write pending-status registers, and write-client GPU snoop override registers.
- End-of-range blocks cover DAGB delay and miscellaneous controls, FIFO/credit fullness status, three DAGB performance counter configuration registers plus result control, L1TLB register read/write control, reserve registers, `DAGB0_SDP_RD_BW_CNTL`, and the beginning of `DAGB0_SDP_PRIORITY_OVERRIDE`.

## Control Flow

There is no runtime control flow in this header slice. It affects execution indirectly through macro expansion in MMHUB driver code.

The typical consuming flow is:

1. MMHUB 3.0.1 code includes `mmhub_3_0_1_offset.h` and this matching `mmhub_3_0_1_sh_mask.h`.
2. Driver code reads or writes a register using SOC15 MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. `REG_SET_FIELD` and `REG_GET_FIELD` style helpers paste the register and field names to locate the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros from this file.
4. The resulting constants are used to pack field values into 32-bit register words or extract field values from hardware state.

Incorrect definitions here can alter control flow in consumers by changing which bits are set, cleared, or decoded during MMHUB initialization, VM/GART programming, fault handling, clock-gating, performance monitoring, client arbitration, and status polling.

## State And Data Effects

- This chunk has no mutable C state and performs no hardware access by itself.
- The macros describe hardware register bit layout for DAGB0 MMHUB state. They are compile-time data used by runtime MMIO paths.
- Visible fields influence or report client virtual-channel selection, read/write arbitration urgency, bandwidth throttling, OSD limiting, TLB-credit behavior, IO/GMI routing controls, read/write address and data burst scheduling, lazy timers, VC credit pools, FIFO fullness/emptiness, pending client work, GPU snoop override enable/value bits, clock-gating controls, parity/check behavior, performance counter selection/control, L1TLB register access, and SDP bandwidth/priority behavior.
- Many status registers expose full-word bitmaps, for example `*_PENDING__BUSY_MASK`, `DAGB0_FIFO_EMPTY__EMPTY_MASK`, `DAGB0_FIFO_FULL__FULL_MASK`, and credit-full masks. Consumers must interpret those bitmaps using the associated hardware client topology rather than treating them as scalar fields.
- The visible `DAGB0_RESERVE1` through `DAGB0_RESERVE4` macros reserve full 32-bit fields. They are still part of the generated ABI and may be used for raw register preservation or compatibility even if not semantically meaningful in current open driver code.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c` directly includes this header with `mmhub/mmhub_3_0_1_offset.h`. It uses generated masks and shifts through `REG_SET_FIELD` and `REG_GET_FIELD` for MMHUB fault status, invalidation requests, TLB setup, L2 cache setup, VM context programming, system aperture programming, clock-gating, and framebuffer location reads.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h` is the matching offset/base-index header. For the DAGB0 registers in this chunk it provides `regDAGB0_*` offsets and base indices; this file provides only field shifts and masks.
- The SOC15 register access layer and AMDGPU helper macros provide the token-pasting contract expected by this header: register names are passed without the `reg` prefix to field helpers and with the `reg` prefix to MMIO address helpers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c` selects `mmhub_v3_0_1_funcs` for relevant ASICs, making this generated register contract part of the GMC/MMHUB initialization path.
- Neighbor headers such as `mmhub_3_0_1_default.h`, later chunks of `mmhub_3_0_1_sh_mask.h`, and nearby MMHUB versions are comparison points, but the visible driver dependency is specifically the 3.0.1 offset/mask pairing.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single incorrect shift or mask can silently pack a value into the wrong hardware field or decode the wrong status bit while still compiling cleanly.
- Shift and mask macros must remain paired for each complete field. This chunk has two fewer mask macros than shift macros because it opens the include guard and ends after three `DAGB0_SDP_PRIORITY_OVERRIDE` shift definitions before that register's masks appear.
- Repeated client blocks are intentionally duplicated. `DAGB0_RDCLI*` and `DAGB0_WRCLI*` instances have matching layouts, but instance numbers identify distinct hardware clients and must not be collapsed unless every token-pasting consumer is updated.
- Full-word masks such as `0xFFFFFFFFL` are intentional for bitmap/status/override registers. Treating them as suspicious overflow or signed constants would be wrong in this generated 32-bit register context.
- Credit and VC fields have narrow masks packed into shared registers. Width or offset mistakes can produce invalid arbitration and back-pressure behavior, with symptoms that may look like hangs, timeouts, or performance regressions rather than immediate faults.
- Clock-gating and parity-related fields in `DAGB0_*_CGTT_CLK_CTRL` and `DAGB0_CNTL_MISC2` affect low-level power and reliability behavior. Incorrect bit definitions can cause hard-to-debug idle, reset, or RAS behavior.
- The include guard opens in this chunk and closes later in the full file, so lines 1-2367 are not a standalone complete header.
- Manual edits are high risk because this is generated hardware metadata. Changes should normally come from the authoritative register database or from a documented hardware erratum.

## Unresolved Cross-Chunk References

- The rest of `DAGB0_SDP_PRIORITY_OVERRIDE` begins immediately after line 2367. The visible fields `OVERRIDE0_PRIORITY`, `OVERRIDE0_CLIENT_ID`, and `OVERRIDE0_ENABLE_DRAM_RD` do not have their masks in this chunk.
- Later chunks contain additional SDP registers after `DAGB0_SDP_PRIORITY_OVERRIDE`, the remainder of MMHUB 3.0.1 field definitions outside DAGB0, and the closing include guard.
- Field defaults are not in this chunk; defaults, where generated, require the matching default header.
- Register offsets and base indices are not in this chunk; absolute MMIO addresses require `mmhub_3_0_1_offset.h` and SOC15 base-address machinery.
- Runtime semantics for fields such as client IDs, VC mapping, pending bitmap positions, performance counter events, and SDP override behavior require the consuming AMDGPU code or the hardware register database. This chunk exposes names and bit positions, not a complete behavioral specification.


### chunk_b39b7f023a2b_0002 lines 2368-4846

# Chunk Research: chunk_b39b7f023a2b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`
Line range: 2368-4846

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.1 register shift/mask header slice. It defines preprocessor constants for register bitfield shifts and masks; it contains no functions, structs, variables, runtime branches, or executable initialization. The API surface is the set of `#define` constants consumed by C code that reads, writes, or composes MMHUB register values.

Within this range there are 2,123 `#define` entries: 1,061 `__SHIFT` definitions and 1,062 mask definitions. The count differs by one because the chunk begins after the first part of `DAGB0_SDP_PRIORITY_OVERRIDE`, so its masks are present here while the initial shift definitions/comment are partly in the previous chunk.

## API Surface

The macro API follows the consistent generated form:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the register mask for that field.
- Full-register low/high address payload fields commonly use mask `0xFFFFFFFFL` for low 32-bit words and small high-word masks such as `0x0000000FL`.
- Boolean control/status fields are single-bit masks; packed selectors, client IDs, VMIDs, counters, credit limits, and virtual-channel fields use multi-bit masks.

Major register families in this chunk:

- Lines 2368-2677: tail of the DAGB0 SDP block, starting inside `DAGB0_SDP_PRIORITY_OVERRIDE`, then defining SDP read/write priorities, client-to-SDP virtual-channel maps, enable, credit/tag/vcc/vcd reserves, error status, request controls, AON/misc controls, arbitration controls, clock-gating timing, and latency sampling.
- Lines 2678-3432: `addressBlock: mmhub_pctldec`, defining PCTL power/deep-sleep controls, deepsleep override/ignore controls, slice 0/1 busy and deepsleep allowance fields, UTCL2/slice miscellaneous controls, RENG execution/RAM access controls, STCTRL register-save ranges/exclusion sets, status fields, PCTL performance counters, and reserved PCTL registers.
- Lines 3433-3491: `addressBlock: mmhub_l1tlb_mmutcl1pfdec`, defining `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS` fields for CAM/LFIFO/RFIFO/credit availability status.
- Lines 3492-3562: `addressBlock: mmhub_l1tlb_mmutcl1pldec` and `mmhub_l1tlb_mmutcl1prdec`, defining L1 performance counter configuration/result controls and low/high result read fields.
- Lines 3563-4559: `addressBlock: mmhub_l1tlb_mmvmtlspfdec`, defining TLS0 control fields, 38 replicated TLS0 control entries, 38 start-address low/high pairs, 38 end-address low/high pairs, invalidate stream/request-pending fields, TLS0 protection fault status/address fields, MMVM L2 SAW controls, SAW context 0 page-table controls and bounds, context-disable fields, SAW pipe busy status, and TLS0 IOMMU fault status/address fields.
- Lines 4560-4701: `addressBlock: mmhub_mmutcl2_mmatcl2dec`, defining MM ATC L2 cache controls, cache data access fields, status/status2, miscellaneous clock-gating controls, memory power light-sleep timing, CGTT clock control, and SDP port clock-enable/receiver fields.
- Lines 4702-4846: start of `addressBlock: mmhub_mmutcl2_mmvml2pfdec`, defining MMVM L2 cache controls, invalidation controls, cache update/status fields, dummy-page fault controls and addresses, invalidate register behavior, L2 protection-fault control defaults, and the beginning of `MMVM_L2_PROTECTION_FAULT_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. Any control behavior is implicit in the hardware fields named by the macros:

- SDP request flow fields configure priority override, virtual-channel mapping, tag/credit reservation, bandwidth/latency sampling, arbitration, and error handling.
- PCTL fields configure MMHUB power-controller behavior such as deepsleep, idle/busy detection, register save/restore ranges, and register-engine execution.
- L1 TLB fields expose per-TLB status, translation stream windows, invalidation request state, and protection/IOMMU fault capture.
- L2 ATC/MMVM fields configure cache behavior, invalidation, page-walk/cache status, fault policy, and fault reporting.

Drivers using these macros are expected to perform the actual read-modify-write sequences, polling, and interrupt/error handling elsewhere.

## State

This header owns no in-memory state. It describes MMIO register state external to the C program:

- DAGB0 SDP state includes enable bits, priorities, VC maps, credits/reserves, error latches, request override policy, arbitration policy, clock gating, and sampled latency metadata.
- PCTL state includes deep-sleep eligibility/override, per-slice busy/allow bits, save/restore register windows, status flags, and performance counter state.
- L1 TLB/TLS0 state includes TLB FIFO/CAM status, many stream-control slots, stream start/end ranges, invalidation state, and fault-capture addresses/status.
- MMVM L2 SAW state includes page-table base/start/end bounds, context enable/disable policy, VMID selection, pipe busy state, and control/status fields for address walking.
- ATC/MMVM L2 state includes cache enable/invalidation/update knobs, clock/memory power state, dummy-page fault configuration, and protection-fault default/interrupt/crash policy.

Because these are bit definitions for hardware registers, incorrect values can directly change GPU memory translation, cache invalidation, power gating, fault routing, and interrupt behavior.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Consumers need the corresponding register offset/address header for MMHUB 3.0.1; this file only supplies field shifts and masks, not register addresses.
- Consumers usually combine these constants with common AMDGPU register helpers/macros for setting or extracting fields, such as read-modify-write wrappers and field-preparation helpers outside this chunk.
- The names and bit positions must match the hardware register specification for MMHUB 3.0.1. They are not self-validating.
- The repeated TLS0 start/end address and control-slot definitions imply external code may index conceptually across stream IDs 0-37, but this header provides only expanded per-register macros.

No local include, type, enum, or function dependency is introduced inside this line range.

## Risks

- Chunk-boundary incompleteness: line 2368 starts mid-register for `DAGB0_SDP_PRIORITY_OVERRIDE`, so a reader of only this chunk sees the later shift fields and all masks but not the register comment or earlier shift fields.
- Chunk-boundary incompleteness: line 4846 ends before the remaining masks for `MMVM_L2_PROTECTION_FAULT_CNTL2`; the following chunk is required for the complete register definition.
- Generated-header drift risk: any manual edit to a shift or mask can silently corrupt register programming because the compiler cannot infer whether bit positions match silicon.
- Pairing risk: every `__SHIFT` must be used with the matching `_MASK` from the same register and field. The file has many repeated field names such as `ENABLE`, `RESERVE`, `ADDR_LO32`, `ADDR_HI32`, and `CNTL*`, so copy/paste mistakes are plausible.
- Width/sign risk: masks use `L` suffix constants. On normal kernel build targets this is expected, but consumers must avoid narrow intermediate types when combining high-bit masks such as `0x80000000L`.
- Hardware sequencing risk: invalidation, fault-clear, power-gating, and clock-gating fields are only constants here. Safe ordering, polling for idle/busy status, and write-one-to-clear semantics must be handled by code outside this chunk.
- Replication risk: the TLS0 stream definitions for IDs 0-37 are expanded manually by generation. Missing or off-by-one generated entries would affect stream aperture and invalidation handling, but this chunk itself contains no generator metadata to validate the sequence.

## Unresolved Cross-Chunk References

- `DAGB0_SDP_PRIORITY_OVERRIDE` begins in the previous chunk. The earlier `OVERRIDE0_*` shift definitions and the register comment are outside this range; this chunk resumes at `OVERRIDE0_ENABLE_DRAM_WR__SHIFT` and continues through all masks.
- `DAGB0` definitions before line 2368 include preceding performance counter, reserve, and bandwidth-control context needed for a complete DAGB0 register map.
- `MMVM_L2_PROTECTION_FAULT_CNTL2` continues after line 4846. This chunk includes shifts for `CLIENT_ID_PRT_FAULT_INTERRUPT`, `OTHER_CLIENT_ID_PRT_FAULT_INTERRUPT`, `ACTIVE_PAGE_MIGRATION_PTE`, `ACTIVE_PAGE_MIGRATION_PTE_READ_RETRY`, and `ENABLE_RETRY_FAULT_INTERRUPT`, plus the first masks through `ACTIVE_PAGE_MIGRATION_PTE_MASK`; remaining masks are outside this chunk.
- Subsequent `MMVM_L2_PROTECTION_FAULT_*` status/address/default/identity aperture definitions visible just after this range are not part of this chunk but are needed to understand the full L2 protection-fault reporting block.


### chunk_81c23c90eec0_0003 lines 4847-7300

# Chunk Research: chunk_81c23c90eec0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`  
Line range: 4847-7300

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.1 register shift/mask header slice. It contains C preprocessor `#define` constants for register bit-field shifts and masks, starting in the tail of `MMVM_L2_PROTECTION_FAULT_CNTL2` and continuing through MMVM L2 protection-fault state, context controls, invalidation engines, page-table address fields, performance counters, shared VM apertures, and ATC L2 performance counter controls.

There are no functions, structs, enums, includes, runtime branches, or executable statements in this range. The exported surface is compile-time macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, each expanding to a hexadecimal integer literal.

## APIs And Exports

- L2 protection-fault macros cover `MMVM_L2_PROTECTION_FAULT_CNTL2` tail fields, MM read/write no-retry interrupt client masks, fault status decode bits, logged fault address registers, default physical fault address registers, context1 identity aperture low/high bounds, identity physical offsets, L2 control/cache/bank/parity/clock-gating/debug fields, and L2 credit-safety groups.
- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL` expose identical per-context virtual-memory control fields: context enable, page-table depth/block size, retry behavior, and interrupt/default routing for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `MMVM_CONTEXTS_DISABLE` exports one bit per context, `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15`.
- `MMVM_INVALIDATE_ENG0_SEM` through `MMVM_INVALIDATE_ENG17_SEM` define semaphore fields for 18 invalidate engines.
- `MMVM_INVALIDATE_ENG0_REQ` through `MMVM_INVALIDATE_ENG17_REQ` define per-engine TLB/cache invalidation request fields: per-VMID invalidate bitmap, flush type, invalidation of L2 PTE/PDE0/PDE1/PDE2 and L1 PTEs, protection-fault status-address clearing, request logging, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG0_ACK` through `MMVM_INVALIDATE_ENG17_ACK` define per-VMID ACK and `PAGE_TABLE_LEVEL` status fields.
- `MMVM_INVALIDATE_ENG0_ADDR_RANGE_LO32/HI32` through engine 17 expose invalidation range fields: 32 low bits of address plus high bits, `ENABLE`, and `FLUSH_ALL_VA_RANGES`.
- `MMVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, and `END_ADDR_*` through context 15 define low/high portions of context page-table base, start, and end logical page numbers.
- `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` plus context0-context15 variants define small-page fragment size, big-page fragment size, and bank select fields.
- `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, and their result-control/result-register macros provide performance counter select ranges, modes, enable/clear controls, start/stop triggers, saturate behavior, low counter bits, high counter bits, and compare values.
- Shared VM/MMIO aperture macros cover PCIe ATS (`MMVM_PCIE_ATS_CNTL`), northbridge MMIO base/limit/control/arbitration, top-of-DRAM registers, framebuffer offset/location, system aperture default/low/high addresses, steering, PF/VF reset and active-function identity, cacheable DRAM/local sysmem/local framebuffer windows, APT control, memory power light-sleep timing, CGTT clock/busy controls, harvest bypass groups, and retained-fault groups.
- ATC L2 performance counter macros define `MM_ATC_L2_PERFCOUNTER_LO/HI`, `MM_ATC_L2_PERFCOUNTER0_CFG`, `MM_ATC_L2_PERFCOUNTER1_CFG`, and `MM_ATC_L2_PERFCOUNTER_RSLT_CNTL`.

## Control Flow

This chunk has no runtime control flow. Compilation only sees a linear sequence of macro definitions and comments. The visible organization is generated-header grouping:

1. Continue the L2 protection-fault/control block that began before this chunk.
2. Enter `// addressBlock: mmhub_mmutcl2_mmvml2vcdec` for per-context VM controls, invalidate engines, page-table address registers, and per-PF/VF fragment-size fields.
3. Enter `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec` for MM VM L2 and MMUTCL2 performance counter configuration/results.
4. Enter shared HV/PF/VC decode blocks for ATS, PCI/MMIO/aperture, framebuffer, AGP, system aperture, and L1 TLB fields.
5. Enter ATC L2 performance counter result and control decode blocks.
6. End just before the next `mmhub_mmutcl2_mmvml2pspdec` block, which starts after this requested range.

Ordering is still important for generated-file review: registers are grouped by address block and by repeated hardware instance number. Driver code normally consumes the macros by name, but regeneration diffs and cross-header consistency checks depend on stable grouping.

## State And Data Model

The state modeled here is MMHUB virtual-memory hardware register layout, not mutable C state. Each field is represented by a pair of macros: a bit position (`__SHIFT`) and a bit mask (`_MASK`). Consumers combine these macros with register read/modify/write helpers elsewhere in AMDGPU.

Major state families visible in this chunk:

- Fault reporting state: `MMVM_L2_PROTECTION_FAULT_STATUS` encodes multiple fault indicators plus client ID, read/write direction, atomic operation flag, VMID, VF/VFID, and PRT state. Adjacent address/default-address registers split logical and physical page addresses into low 32-bit and high 4-bit fields.
- VM context state: all 16 contexts share the same field layout for page-table enable/depth/block size and protection-fault interrupt/default policy.
- Invalidation state: 18 invalidate engines share semaphore, request, acknowledgment, and address-range layouts. Request fields can target VMIDs and specific cache/page-table levels; ACK fields report per-VMID completion plus page-table level.
- Address aperture state: page-table base/start/end and aperture/window registers split logical or physical page numbers across low and high registers. Many masks are full-width low 32-bit values plus narrow high nibble or high-address fields.
- Cache and bank state: L2 control, bank-select, cache parity, PTE cache dump, and per-PF/VF fragment-size macros describe cache partitioning, bank selection, parity injection/checking, and fragment sizing.
- Virtualization state: PF/VF reset, active function ID, VFID, per-PF/VF fragment sizes, harvest bypass groups, and group retained-fault status are exposed as bitfields.
- Performance counter state: MM VM L2, MMUTCL2, and ATC L2 counters use a common pattern of configurable event select ranges, counter modes, enable/clear bits, result counter selection, start/stop triggers, saturation control, and low/high result registers.

## Dependencies

This chunk depends on the outer header context for the include guard, license, generated naming convention, and earlier/later register groups. It has no local `#include` directives.

Practical consumers depend on matching AMDGPU register offset/name headers in the same generated ASIC register tree. This file provides field positions and masks only; it does not provide register addresses or reset defaults. Typical users are MMHUB/GMC/VM setup, fault handling, TLB invalidation, aperture programming, SR-IOV virtualization, clock-gating, and performance-counter code that include this header and use exact macro names with register access helpers.

The macro values also depend on the hardware register specification for MMHUB 3.0.1. The file appears generated, so the authoritative source for field meanings, reserved bits, access type, and reset values is outside this chunk.

## Risks And Fragility

- The range starts mid-register: only the final two `MMVM_L2_PROTECTION_FAULT_CNTL2` mask definitions are visible here. A merged report needs the previous chunk to describe that register completely.
- The repeated context, invalidate-engine, page-table-address, and fragment-size groups are highly regular. Manual edits can create one-off drift that compiles cleanly but targets the wrong hardware bit.
- The chunk uses preprocessor macros with no type safety. Overlapping masks, wrong shifts, duplicate names, or stale generated values are not detected until consumers exercise affected register programming.
- Many values are full-width masks such as `0xFFFFFFFFL`; consumers must still apply the matching shift/mask convention correctly and avoid sign/width assumptions when composing 32-bit register values.
- Address fields are split across low/high registers with narrow high masks. Incorrect pairing of `LO32` and `HI32` macros can silently truncate logical or physical page numbers.
- Invalidation request bits affect TLB/cache coherency. Misusing `PER_VMID_INVALIDATE_REQ`, page-table-level invalidation bits, or range fields can leave stale translations or over-flush unrelated address spaces.
- Several names differ only by index (`CONTEXT10` vs `CONTEXT1`, `ENG10` vs `ENG1`). Mechanical search/replace and hand-written tables are easy places to introduce wrong macro references.
- Address-block comments are nonsemantic to C but important for generated-header structure. Moving definitions across them would mislead reviewers and may break scripts that parse generated headers by block.
- This chunk ends immediately before a new address block. A chunk merge must avoid attributing `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` and following PSP/IOMMU controls to this range.

## Unresolved Cross-Chunk References

- The full `MMVM_L2_PROTECTION_FAULT_CNTL2` register starts before line 4847, so its shift definitions and first masks are outside this chunk.
- Earlier chunks likely contain the beginning of the MMHUB L2 protection-fault/control section, the include guard, and the first address-block declarations needed for complete file-level structure.
- The next chunk begins with `// addressBlock: mmhub_mmutcl2_mmvml2pspdec` and continues with translation bypass, IOMMU, and fault-control macros that are not part of this requested range.
- Corresponding `mmhub_3_0_1_offset.h`, default-value headers, and AMDGPU MMHUB/GMC source files are needed to identify register addresses, reset values, access sequencing, and concrete call sites.
- Hardware semantics for fields such as `FLUSH_TYPE`, `PAGE_TABLE_LEVEL`, `BANK_SELECT`, `LOCAL_SYSMEM_APERTURE_CNTL`, `MTYPE`, and performance `PERF_SEL` event IDs are not defined in this mask header slice.


### chunk_2d1628061934_0004 lines 7301-7483

# Chunk Research: chunk_2d1628061934_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`
Line range: 7301-7483

## Scope

This chunk is the final section of the generated MMHUB 3.0.1 shift/mask header. It defines bit positions and masks for several MMUTCL2/MMVM/MMUTC/ATC L2/MML2TLB registers, then closes the file's header guard with `#endif`.

The file is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c` together with `mmhub_3_0_1_offset.h`. This chunk provides field layout constants only; the paired offset header provides register addresses such as `regMMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `regMMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_HI`, and `regMML2TLB_PERFCOUNTER_HI`.

## APIs And Constants

The exported API surface is a set of preprocessor macros consumed by AMDGPU register helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`.

- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`: two 16-bit VMID bitmaps. `TRANS_BYPASS_VMIDS` occupies bits 0-15 and `GPA_MODE_VMIDS` occupies bits 16-31.
- `MMVM_IOMMU_CONTROL_REGISTER`: single `IOMMUEN` enable bit at bit 0.
- `MMVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`: `PERFOPTEN` bit at bit 13.
- `MMUTC_TRANSLATION_FAULT_CNTL0`: low 32 bits of `DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB`.
- `MMUTC_TRANSLATION_FAULT_CNTL1`: high/default attributes for translation-fault fallback: low 4 bits of default physical-page-address MSB plus `DEFAULT_IO`, `DEFAULT_SPA`, and `DEFAULT_SNOOP` at bits 4, 5, and 6.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`: `ENABLE` bit at bit 0.
- `MM_ATC_L2_IOV_MODE_CNTL`: `PSEUDO_IOV_EN` bit at bit 0.
- `MML2TLB_TLB0_STATUS`: status bits for `BUSY`, `FOUND_PARITY_ERRORS`, and `FOUND_APERTURE_FAULTS`.
- `MML2TLB_TMZ_CNTL`: `TMZ_MODULATION` bit at bit 0.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_LO`: low 32 address bits for a translation-assist request.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_HI`: high request fields for address nibble, `VMID`, `VFID`, `VF`, `GPA`, read/write/execute permissions, `CLIENT_ID`, and `REQ`.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_RESPONSE_LO`: low 32 response address bits.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_RESPONSE_HI`: high response fields for address nibble, permissions, fragment size, snoop/SPA/IO attributes, TMZ/no-PTE status, memory type, memory log, `NACK`, LLC allocation, and final `ACK`.
- `MMUTCL2_L2TLB_CREDIT_SAFETY_FETCH_RDREQ`: 10-bit `CREDITS` field and `WRITE` strobe at bit 10.
- `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG`: four identical performance counter configuration layouts with `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`.
- `MML2TLB_PERFCOUNTER_RSLT_CNTL`: selector/control fields for result collection: counter select, start trigger, stop trigger, enable-any, clear-all, and stop-all-on-saturate.
- `MML2TLB_PERFCOUNTER_LO` and `MML2TLB_PERFCOUNTER_HI`: low 32 counter bits, plus high 16 counter bits and a high-register 16-bit compare value.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is compile-time expansion of field names into numeric shift and mask constants. Runtime sequencing is imposed by callers that combine these constants with MMHUB register read/write helpers.

The only structural control-flow-like boundary is the final `#endif` at line 7483, which closes the header guard for the entire generated header.

## State And Hardware Semantics

The macros describe persistent MMHUB register state and transient hardware handshake/status state:

- VM translation state: VMID translation bypass and GPA-mode bitmaps alter how selected VMIDs are translated.
- IOMMU state: `IOMMUEN` enables the IOMMU-facing path, while `PERFOPTEN` toggles a performance optimization mode.
- Fault fallback state: translation fault control registers define a default physical page address and memory attributes used on translation fault handling.
- GPUVA/VMID translation assist state: request and response registers encode request identity, virtualization fields, permissions, client ID, address fragments, memory attributes, `REQ`, `ACK`, and `NACK`.
- ATC/L2 state: pseudo-IOV mode and TMZ modulation affect address translation/cache behavior.
- TLB status: status bits expose busy, parity error, and aperture fault state.
- Performance counter state: counter configuration and result-control registers select events, enable/clear counters, set triggers, stop on saturation, and read 48-bit counter values plus compare data.

## Dependencies

This chunk depends on external conventions rather than local code:

- Register addresses come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h`; this chunk only supplies field layout.
- AMDGPU code includes this header in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c`, making the fields available to `REG_SET_FIELD()` and `REG_GET_FIELD()` users.
- The actual register access path is through SOC15/MMHUB helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and offset variants in AMDGPU code, outside this chunk.
- This `mmhub_3_0_1` generated header set appears to have no matching `mmhub_3_0_1_default.h` in the repository, so reset/default values for these registers are not supplied by a sibling default header.

## Risks

- Bitfield mistakes are high impact: a wrong shift or mask can enable translation bypass, alter IOMMU behavior, change fault fallback addresses, or misreport translation-assist handshakes.
- Several registers use full-width or near-full-width fields. Callers must mask and shift through the provided helpers; open-coded arithmetic can accidentally leak reserved bits.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_HI__GPA_MASK` spans bits 13-14 (`0x00006000L`) while the shift is `0xd`; callers must treat this as a multi-bit field, not a boolean.
- Translation-assist request/response fields include virtualization identifiers and permission bits. Incorrect programming could cross VM/VF boundaries or produce incorrect page permissions.
- Performance counter control has clear/enable and trigger bits in the same register layouts. Read-modify-write ordering matters to avoid clearing counters unexpectedly or collecting stale values.
- The final `#endif` means any missing or duplicated guard context in earlier chunks affects this chunk's syntactic validity, but that cannot be fully validated from this slice alone.

## Unresolved Cross-Chunk References

- The opening header guard, license, generated-file provenance, and earlier macro groups are outside this chunk.
- Address definitions for all registers named here are in `mmhub_3_0_1_offset.h`, not in this source slice.
- Any direct runtime use of these specific fields is not visible in this chunk. Repository search found the header included by `mmhub_v3_0_1.c`, but no direct references to the specific late-file field macro names in AMDGPU C code.
- Neighboring chunks likely cover earlier MMHUB VM/L2/protection-fault registers used by `mmhub_v3_0_1.c`; this chunk's fault-control and translation-assist macros should be interpreted with those broader MMHUB initialization and fault-reporting paths.

