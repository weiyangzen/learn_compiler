# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1076793dce5c_0001: lines 1-2374
- chunk_bc38a84b5e89_0002: lines 2375-4754
- chunk_24801aeb7a48_0003: lines 4755-6943

## Synthesized Findings

### chunk_1076793dce5c_0001 lines 1-2374

# Chunk Research: chunk_1076793dce5c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`
Line range: 1-2374

## Scope And Purpose

This chunk is the opening portion of an AMDGPU MMHUB 4.1.0 generated register field header. It begins with the AMD permissive license, the include guard `_mmhub_4_1_0_SH_MASK_HEADER`, and the `mmhub_dagb_dagbdec` address block. The visible API surface is entirely preprocessor constants: field shift macros named `REGISTER__FIELD__SHIFT` and bitmask macros named `REGISTER__FIELD_MASK`.

There are no C functions, structs, enums, inline helpers, runtime branches, or local data objects in this chunk. Its purpose is to publish bit positions and masks that other AMDGPU register programming code can combine with corresponding MMHUB register offset definitions.

Within lines 1-2374 the chunk defines 2,177 preprocessor macros: one include-guard macro, 1,101 `__SHIFT` constants, and 1,075 `_MASK` constants. The chunk covers almost all `DAGB0_*` field definitions and ends immediately after starting `DAGB1_RDCLI0`.

## Exported API Surface

The header exports raw C preprocessor symbols. Consumers normally use these with register read/modify/write helpers, shifting field values by `*_SHIFT` and masking with `*_MASK`.

Main visible groups:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client routing and bandwidth/OSD controls. Each client has fields for virtual channel, TLB credit checking, high/low urgency, max/min bandwidth enable and value, OSD limiter enable, and max OSD.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: write client equivalents with the same repeated field layout as read clients.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: global read/write client and virtual-channel bandwidth windows and round-robin controls.
- `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`: priority override fields for IO and GMI paths, including override enable bits, priority values, client IDs, and common priority.
- `DAGB0_RD_ADDR_DAGB`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: enable, jump-ahead, self-init, identity, jump-mode, and write-data behaviors for DAGB address/data paths.
- Clock-gating groups: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB0_SDP_CGTT_CLK_CTRL` expose delay, hysteresis, minimum MGLS, CGLS disable, light-sleep disable, and busy override fields.
- Per-client burst/timer tables: `DAGB0_RD_ADDR_DAGB_MAX_BURST{0,1,2}`, `DAGB0_RD_ADDR_DAGB_LAZY_TIMER{0,1,2}`, `DAGB0_WR_ADDR_DAGB_MAX_BURST{0,1,2}`, `DAGB0_WR_ADDR_DAGB_LAZY_TIMER{0,1,2}`, `DAGB0_WR_DATA_DAGB_MAX_BURST{0,1,2}`, and `DAGB0_WR_DATA_DAGB_LAZY_TIMER{0,1,2}` map client groups 0-7, 8-15, and 16-23 into 4-bit fields.
- Virtual-channel controls: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, and IO/GMI VC controls expose storage credits, bandwidth limits, OSD limiter state, and max OSD values.
- Pending/busy state groups: read and write pending macros cover `ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, `ASK2ARB_PENDING`, `ASK2DF_PENDING`, `OSD_PENDING`, `ASK_OSD_PENDING`, plus write DBUS pending groups.
- Credit and FIFO groups: `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_WR_DATA_FIFO_CREDIT_CNTL1`, `DAGB0_WR_ATOMIC_FIFO_CREDIT_CNTL1`, `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_RD_CREDITS_FULL`, and `DAGB0_WR_CREDITS_FULL`.
- Error and diagnostics groups: `DAGB0_SDP_ERR_STATUS`, `DAGB0_FATAL_ERROR_CLEAR`, `DAGB0_FATAL_ERROR_STATUS0` through `DAGB0_FATAL_ERROR_STATUS4`, `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, `DAGB0_CNTL_MISC2`, reserves, L1 TLB register read/write control, and performance counter control/result fields.
- SDP groups: `DAGB0_SDP_RD_BW_CNTL`, `DAGB0_SDP_PRIORITY_OVERRIDE`, `DAGB0_SDP_RD_PRIORITY`, `DAGB0_SDP_WR_PRIORITY`, CLI-to-SDP VC maps, SDP enable/credits/reserve fields, request control, AON/misc controls, arbitration controls, latency sampling, and GPU snoop override controls.
- `DAGB1_RDCLI0`: only the first three shift macros are visible before the chunk ends.

## Control Flow

There is no executable control flow. The only preprocessor control flow is the include guard:

- `#ifndef _mmhub_4_1_0_SH_MASK_HEADER`
- `#define _mmhub_4_1_0_SH_MASK_HEADER`

The matching `#endif` is outside this chunk. Inclusion behavior is therefore unresolved until a later chunk confirms the guard closes correctly. All other visible lines are comments or `#define` constants.

## State Model

This chunk has no mutable state of its own. It models hardware state indirectly through bit layouts for memory-mapped MMHUB DAGB registers.

State categories represented by the macros include:

- Per-client read/write configuration for 24 DAGB0 clients.
- Per-VC bandwidth, credit, priority, and OSD limiter state.
- Clock gating and busy override state for DAGB, L1TLB, and SDP paths.
- Pending/busy indications for client request pipelines.
- FIFO fullness/emptiness and credit fullness observations.
- Performance counter select, enable, clear, trigger, and result fields.
- SDP request, priority, reserve-credit, arbitration, misc, error, and latency-sampling state.
- Fatal-error status state containing validity, client ID, address fragments, tags, VF/VFID, operation/unit fields, security level, memory/logging/error cause bits, and priority/chain/full/drop details.

The macros do not validate values placed into fields. Callers must keep writes within each mask's width and must understand whether a field is read-only, write-only, write-one-to-clear, sticky, or side-effecting from the hardware specification or companion driver code.

## Dependencies And Integration

Visible direct dependencies are minimal: this chunk does not include other headers. It depends on C preprocessing and the convention used across AMDGPU generated ASIC register headers.

Expected integration dependencies outside this chunk:

- Corresponding MMHUB 4.1.0 offset headers, likely in the same directory, are needed to pair `DAGB0_*` field masks with actual register addresses such as `regDAGB0_*`.
- AMDGPU register access helpers and bitfield helper macros likely consume these constants when programming or decoding MMHUB hardware state.
- Other generated MMHUB versions in the tree expose similar symbol families; consumers must include the version that matches the target ASIC IP block.

The `L` suffix on mask constants makes them long integer constants. Consumers should still be careful about type width and signedness when combining full-width masks such as `0xFFFFFFFFL` or high-bit masks such as `0x80000000L`.

## Risks And Edge Cases

- Generated header drift is high risk. A single incorrect mask or shift silently corrupts hardware register programming or diagnostics.
- Several visible field names have a `__SHIFT` macro but no matching `_MASK` macro in this chunk. These may be intentional reserved/omitted fields, generator omissions, or masks that appear outside the chunk. Visible examples include `DAGB0_RD_CNTL_MISC__IO_BYPASS_COMPRESSION`, `DAGB0_WR_CNTL_MISC__FORCE_BYPASS_DCC`, `DAGB0_WR_CNTL_MISC__DCC_FORCE_BYPASS_128B`, `DAGB0_WR_CNTL_MISC__MAP_COMP_MODE0`, `DAGB0_SDP_ERR_STATUS__SDP_RDRSP_METADATA_ERROR`, `DAGB0_SDP_ERR_STATUS__WR_DATAPARITY_ERROR`, `DAGB0_CNTL_MISC__CLI_FATAL_EDGE_MODE`, several `DAGB0_SDP_REQ_CNTL` 64-byte alignment/upsize fields, and several `DAGB0_FATAL_ERROR_STATUS4` fields.
- `DAGB0_RDCLI_ASK2DF_PENDING__NUM` and `DAGB0_WRCLI_ASK2DF_PENDING__NUM` have only shift macros visible, unlike neighboring pending groups that have `BUSY_MASK` fields.
- The chunk ends mid-register at `DAGB1_RDCLI0`, with only `VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH` shift macros visible. Any report for the whole file must merge this with the next chunk before treating `DAGB1_RDCLI0` as complete.
- Many groups are repeated by index. Manual edits to only one repeated client or VC definition are especially dangerous because inconsistencies are hard to spot in generated data.
- Some fields are status/clear/control fields in the same register families. Callers must not infer safe read-modify-write behavior from mask names alone, especially around `CLEAR_ERROR_STATUS`, fatal-error clear/status registers, busy override bits, and performance counter clear bits.
- Header include guard completion is outside this chunk, so standalone parsing of only this chunk would leave an unterminated conditional.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_mmhub_4_1_0_SH_MASK_HEADER` is not visible in lines 1-2374.
- The complete `DAGB1_*` register field set starts at the end of this chunk and continues in later chunks.
- Any later `DAGB2_*`, additional address blocks, or repeated MMHUB instances are outside this chunk.
- Whether shift-only fields have masks later in the file cannot be determined from this chunk for fields whose register group is otherwise visible here; a whole-file merge should verify this against the complete generated header.
- Actual register offsets, base indices, access semantics, reset values, and hardware side effects are outside this `*_sh_mask.h` chunk and must be resolved from companion offset headers, register specs, and AMDGPU call sites.


### chunk_bc38a84b5e89_0002 lines 2375-4754

# Chunk Research: chunk_bc38a84b5e89_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`
Line range: 2375-4754

## Scope

This chunk is a middle slice of the generated AMDGPU MMHUB 4.1.0 shift/mask header. It contains preprocessor constants only: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The chunk starts inside the `DAGB1_RDCLI0` register field list, continues through the rest of the visible DAGB1 read-client/read-address/SDP definitions, then covers three address blocks: `mmhub_pctldec`, `mmhub_mmutcl2_mmvmsharedpfdec`, and the start of `mmhub_mmutcl2_mmvml2pfdec`. It ends inside the `MMVM_L2_MM_GROUP_RT_CLASSES` mask list; the final masks for groups 29-31 and later MMVM L2 registers are outside this requested range.

## APIs And Data Defined

- Public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,172 `#define` lines: 1,096 visible shift constants and 1,076 visible mask constants. The mismatch is caused by the requested line boundaries cutting through `DAGB1_RDCLI0` at the start and `MMVM_L2_MM_GROUP_RT_CLASSES` at the end.
- These macros are field metadata for companion register offset macros in `mmhub_4_1_0_offset.h`, for example `regMMVM_L2_PROTECTION_FAULT_CNTL`, `regMMMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, and `regDAGB1_RDCLI*`.
- Consumers normally access them through token-pasting helpers such as `REG_SET_FIELD(value, MMVM_L2_PROTECTION_FAULT_CNTL, FIELD, new_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`, where the helper expands to the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

Major visible register families include:

- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: read-client virtual-channel selection, TLB-credit checks, urgency thresholds, maximum/minimum bandwidth controls, OSD limiter enable, and max outstanding request fields. `DAGB1_RDCLI0` is incomplete in this chunk because its first shift fields are in the previous chunk.
- DAGB1 read datapath controls: `DAGB1_RD_CNTL`, `DAGB1_RD_IO_CNTL`, `DAGB1_RD_GMI_CNTL`, `DAGB1_RD_ADDR_DAGB`, clock-gating controls, max-burst and lazy-timer fields for clients 0-23, per-VC credit/enable/urgent fields, IO/GMI VC controls, TLB credit, pending/busy status words, FIFO/credit status, reserves, and performance counters.
- DAGB1 SDP controls: bandwidth control, priority override, read priority, client-to-SDP VC mapping, enable/credits, tag and VCC reserve controls, request behavior, always-on link manager controls, arbitration, clock-gating, and latency sampling fields.
- `mmhub_pctldec` power/control block: `PCTL_CTRL`, MMHUB deep-sleep masks and overrides, per-slice deep-sleep allow/busy/misc fields, register-engine execution and RAM index/data fields, state-control register save ranges and exclusions, PCTL status, performance counters, and reserved word/byte/bit fields.
- `mmhub_mmutcl2_mmvmsharedpfdec` shared VM/aperture block: NB MMIO base/limit, PCI control/arbitration, top-of-DRAM fields, frame-buffer offset, system aperture default address fields, steering, virtual reset request, cacheable/local memory aperture ranges, local FB lock, MMUTCL2 clock/busy controls, active VF/PF function ID, harvested group bypass, and group returned-fault status.
- `mmhub_mmutcl2_mmvml2pfdec` L2 VM block start: L2 cache controls, invalidate/cache controls, L2 status and parity indicators, dummy-page fault controls and address fields, invalidate control, protection fault controls/status/address/default-address fields, identity aperture and physical offset fields, L2 control 4, and the start of MM group real-time class bits.

## Control Flow

There is no direct runtime control flow in this header slice. All behavior is indirect through compiled register access code.

The typical consuming flow is:

1. A MMHUB 4.1.0 implementation includes `mmhub_4_1_0_offset.h` and this shift/mask header.
2. Driver code reads or constructs a 32-bit MMIO register value using `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or related SOC15 helpers.
3. Field helpers paste a register token and field token into this chunk's `__SHIFT` and `_MASK` macro names.
4. The helper clears, extracts, or inserts the field value with the mask and shift.

The directly visible consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c`, which includes this header and uses `MMVM_L2_PROTECTION_FAULT_CNTL2` and `MMVM_L2_PROTECTION_FAULT_CNTL` fields while programming active page migration read retry and default protection-fault handling.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants define how driver code interprets and modifies MMHUB hardware register state.
- DAGB1 definitions affect read-request routing and scheduling state when consumed: virtual-channel assignment, request urgency, per-client bandwidth limits, outstanding limits, burst/lazy timing, TLB-credit behavior, SDP request flow, arbitration, and performance counter setup.
- PCTL definitions affect power-management and deep-sleep state when consumed: MMHUB power gating, deep-sleep request/override masks, interlock/fence status, register-engine operation, saved-register ranges, and performance counter configuration.
- MMVM shared definitions affect memory-aperture and virtualization state: MMIO windowing, top-of-DRAM, FB offset, system aperture default address, VF/PF reset and active function IDs, local/cacheable aperture ranges, clock-gating busy behavior, harvested groups, and group fault status.
- MMVM L2 definitions affect address-translation cache and fault-handling state: L2 cache enable/partitioning, TLB/L2 invalidation policy, dummy-page behavior, protection-fault interrupt routing, crash-on-fault policy, fault status decoding, fault/default addresses, and identity mapping aperture fields.

## Dependencies

- Companion offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_offset.h` supplies the `reg*` register offsets and base indexes for the field names in this chunk.
- Direct implementation consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c` includes this header and programs MMHUB VM/aperture/protection-fault registers.
- Field helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` spelling.
- SOC15 MMIO access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET` depend on the offset header for register addresses and on this header for field packing/unpacking.
- Closely related generated MMHUB versions, such as `mmhub_3_0_2_sh_mask.h`, show similar field layouts, but this file is the specific MMHUB 4.1.0 ABI contract and should not be treated as interchangeable.

## Risks And Invariants

- The key invariant is generated-register-map fidelity. Any numeric shift or mask change can silently alter the wrong hardware bits while still compiling.
- Macro names are API. Token-pasting consumers require exact register and field spelling, including the double-underscore convention and `_MASK`/`__SHIFT` suffixes.
- Shift and mask pairs must stay consistent. A field helper assumes the mask covers the bit range beginning at the paired shift.
- Whole-register masks such as `0xFFFFFFFFL` are intentional for busy/status/address fields and should not be narrowed by cleanup tools.
- Repeated register shapes are intentional: `DAGB1_RDCLI0-23`, max-burst/lazy-timer groups, VC controls, deep-sleep bitmaps, slice0/slice1 controls, register-save ranges, reserved registers, and performance counters all repeat patterned fields.
- Some fields are security or fault-policy sensitive. Incorrect MMVM protection-fault bits can change whether invalid accesses redirect to a dummy/default page, interrupt, or crash on retry/no-retry faults.
- SR-IOV behavior depends on higher-level code avoiding PF-only registers for VFs; this chunk only exposes field positions and cannot encode access policy.
- Power-management fields in PCTL can affect deep-sleep, power-gating, interlocks, and register-save/restore behavior. Incorrect masks can cause hangs, lost state, or impossible idle/power transitions.
- The requested range is not a syntactically complete logical section: it starts and ends inside register field groups, so chunk-local pair/count checks must account for adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 2375 contain the opening license/include guard, the beginning of `mmhub_dagb_dagbdec`, all DAGB0 definitions, and the first `DAGB1_RDCLI0` fields (`VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH`) that pair with masks visible in this chunk.
- Lines after 4754 contain the remaining `MMVM_L2_MM_GROUP_RT_CLASSES` masks for groups 29-31 plus subsequent MMVM L2 definitions such as reserved client-ID bank selection and cache parity controls.
- The full semantics of many DAGB1 fields depend on the companion offset header's register addresses and on the code paths that actually program read clients, SDP arbitration, power control, and MMVM L2 state.
- `mmhub_v4_1_0.c` exposes some MMVM protection-fault usage, but no complete DAGB1 or PCTL programming flow is visible in this chunk alone.
- Hardware reset/default values, allowed field encodings, and generated-source provenance are not present in this header slice; they remain external to the chunk.


### chunk_24801aeb7a48_0003 lines 4755-6943

# Chunk Research: chunk_24801aeb7a48_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

Line range: 4755-6943

## Scope

This chunk is the final portion of a generated AMD MMHUB 4.1.0 register shift/mask header. It contains only C preprocessor constants: every visible API is a `#define` for a register field shift or register field mask, and the file closes the include guard with `#endif` at line 6943. There are no functions, structs, enums, inline helpers, conditionals, runtime branches, storage definitions, or direct hardware accesses in this chunk.

The chunk begins in the middle of the `MMVM_L2_MM_GROUP_RT_CLASSES` register family with masks for groups 29-31 only. The corresponding register comment and shifts for groups 0-28 are outside this chunk.

## APIs And Exported Constants

The exported surface is a large set of compile-time macros following the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field, generally as a `...L` long integer literal.

Major visible macro groups are:

- `MMVM_L2_BANK_SELECT_RESERVED_CID` and `MMVM_L2_BANK_SELECT_RESERVED_CID2`: read/write client ID, enable, invalidation mode, private invalidation, and fragment-size fields for reserved L2 bank selection client IDs.
- `MMVM_L2_CACHE_PARITY_CNTL`: parity-check enables and forced parity mismatch injection controls for 4K PTE, bigK PTE, and PDE caches, including forced bank/cache/associativity selectors.
- `MMVM_L2_CGTT_CLK_CTRL`, `MMVM_L2_CGTT_BUSY_CTRL`, and `MMVM_L2_CNTL5`: L2 clock-gating timing, low-power disable/override, walker priority, PDE fetch allocation/MTYPE controls, fine-grain clock-gating overrides, and ATC invalidation request behavior.
- `MMVM_L2_GCR_CNTL`, `MMVM_L2_PTE_CACHE_DUMP_CNTL`, `MMVM_L2_PTE_CACHE_DUMP_READ`, and `MMVM_L2_BANK_SELECT_MASKS`: GCR enable/client ID, PTE cache dump addressing/readout, and bank select masks.
- Credit-safety registers for UTCL2 and VML2 paths: `MMUTCL2_CREDIT_SAFETY_GROUP_RET_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_NOCDC`, `MMVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, and `MMVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`. Each uses a 10-bit `CREDITS` field and an `UPDATE` bit.
- Address block `mmhub_mmutcl2_mmvml2prdec`: low/high result registers for `MMMC_VM_L2_PERFCOUNTER` and `MMUTCL2_PERFCOUNTER`; high halves also contain `COMPARE_VALUE`.
- Address block `mmhub_mmutcl2_mmvml2pldec`: performance counter config families for eight `MMMC_VM_L2_PERFCOUNTER[0-7]_CFG` counters and four `MMUTCL2_PERFCOUNTER[0-3]_CFG` counters, plus result-control registers. Config fields include `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; result-control fields include selected counter, start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- Address block `mmhub_mmutcl2_mmvmsharedvcdec`: framebuffer, AGP, and system aperture boundaries plus `MMMC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enable, system access mode, unmapped aperture behavior, advanced driver model, ECO bits, and memory type.
- Address block `mmhub_mmutcl2_mmvml2vcdec`: the largest group in this chunk, defining VM context controls, context disable bits, invalidate-engine semaphore/request/ack/range fields, page table base/start/end registers, and per-PF/VF PTE cache fragment sizes.
- Address block `mmhub_mmutcl2_mmvml2pspdec`: translation bypass by VMID, GPU-host translation enable, GPUVA VMID translation assist, IOMMU enable/performance optimization, translation-fault default physical page behavior, and VSCH power status.

## Control Flow

There is no executable control flow. The practical control behavior is encoded indirectly by bitfield definitions that other driver code can compose into MMIO register values:

- Context configuration repeats for contexts 0-15. Each `MMVM_CONTEXT<n>_CNTL` defines enables for the context, page table depth/block size, retry policy, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `MMVM_CONTEXTS_DISABLE` provides one bit per VM context, letting users of this header disable contexts 0-15 through a single maskable register.
- Invalidation control repeats for engines 0-17. Each engine has a one-bit semaphore, a request register selecting VMIDs and flush/invalidation types, an acknowledgement register, and low/high logical address range fields.
- Page table range programming repeats for contexts 0-15. Each context exposes base address low/high fields containing the page directory entry, plus start/end logical page number low/high fields.
- Performance counting has a typical configure/read/control flow: select events and modes through `*_PERFCOUNTER*_CFG`, enable or clear counters, read low/high result halves, and control result capture through `*_PERFCOUNTER_RSLT_CNTL`.

## State Model

This header does not own mutable software state. It describes hardware state layout for the MMHUB/MMUTCL2/MMVML2 register blocks. The state represented by the macros includes:

- L2 cache and TLB behavior: cache parity checking/injection, clock gating, walker priority, PTE cache fragment size, PTE cache dump selectors, and bank selection.
- VM translation context state: enable/disable bits, page table topology, fault retry and fault handling policy, page table base/start/end ranges, and per-context cache fragment sizing.
- Invalidation engine state: per-engine busy/semaphore bit, request VMID mask, flush type, specific L1/L2/PDE invalidation targets, protection-fault status clearing, request logging, 4K-only restriction, acknowledgement VMID mask, and invalidation address range.
- Aperture state: framebuffer, AGP, and system aperture base/top/logical-address fields.
- IOMMU/translation-assist state: VMID bypass and GPA-mode masks, GPU-host translation enable, IOMMU enable, performance optimization enable, translation fault default physical address and attributes, and VSCH powered-down status.
- Performance monitor state: event selection, range selection, mode, enable/clear, trigger selection, saturation behavior, and low/high counter values.

## Dependencies And Integration Points

No local `#include` directives or external symbols appear in this chunk. The only visible dependency is the file-level include guard closed at line 6943, whose opening is in an earlier chunk.

The macros are intended to be paired with register offset definitions from the corresponding MMHUB 4.1.0 offset header and with common AMDGPU register helper code that writes masked bitfields into MMIO registers. Consumers must supply the register addresses and use the `__SHIFT`/`_MASK` constants consistently. The repeated generated names imply integration with AMDGPU MMHUB, VM, GART, IOMMU, invalidation, and perf-counter setup paths, but the actual reads/writes are outside this chunk.

## Risks And Edge Cases

- Because this is generated register metadata, a single incorrect bit position or mask silently changes hardware programming. High-risk groups are VM context fault policy, invalidate requests, page table base/start/end ranges, and translation bypass/IOMMU controls.
- The repeated context and engine families are easy to update inconsistently. Contexts 0-15 and invalidate engines 0-17 should remain structurally identical unless the hardware specification deliberately differs.
- Address fields are split across low/high registers with different widths. Page table base fields are full 32-bit low/high values, but start/end high fields expose only 4 bits, and invalidate address-range high fields expose 5 bits. Consumer code must not assume all high halves are full-width.
- `MMVM_L2_CNTL5` exposes shifts for `UTCL2_ATC_INVREQ_REPEATER_FGCG_OFF` and `UTCL2_ONE_OUTSTANDING_ATC_INVREQ`, but this chunk only shows masks through `UTCL2_ATC_REQ_FGCG_OFF_MASK`. That could be a generated omission, an intentional reserved/unmasked field, or the remaining masks may be absent in the source. Consumers relying on those two shift names need to confirm whether masks exist elsewhere or must construct them manually.
- `MMVM_L2_MM_GROUP_RT_CLASSES` is partially visible at the chunk start, so research for this chunk cannot validate the full group-to-bit mapping for groups 0-28.
- The `L` suffix on masks may depend on platform `long` width in generic C expressions. Linux kernel code usually treats these as unsigned register constants through helper macros, but careless signed arithmetic around high-bit masks such as `0x80000000L` can be risky.

## Unresolved Cross-Chunk References

- The include guard opening, license, and any generator provenance comments are in earlier lines.
- `MMVM_L2_MM_GROUP_RT_CLASSES` starts before this chunk; only the final group masks are visible here.
- Related L2/MMUTCL2/MMVML2 register families before line 4755 likely define surrounding control registers that contextualize the cache, bank-select, credit-safety, and real-time-class fields.
- Register address macros are not present in this `_sh_mask.h` chunk and are expected in a companion offset header.
- Runtime users that apply these masks are outside this file, so actual sequencing requirements for page-table programming, invalidation requests, IOMMU enablement, and perf-counter reads cannot be confirmed from this chunk alone.

