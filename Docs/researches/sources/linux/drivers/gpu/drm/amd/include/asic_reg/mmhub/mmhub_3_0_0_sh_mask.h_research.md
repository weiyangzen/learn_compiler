# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_28f0525d3ef2_0001: lines 1-2378
- chunk_72c132872458_0002: lines 2379-4762
- chunk_e0e5ba442fde_0003: lines 4763-7208
- chunk_cf620872d40e_0004: lines 7209-7478

## Synthesized Findings

### chunk_28f0525d3ef2_0001 lines 1-2378

# Chunk Research: chunk_28f0525d3ef2_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening portion of an AMDGPU generated register field header for MMHUB 3.0.0. It contains the copyright/license block, include guard `_mmhub_3_0_0_SH_MASK_HEADER`, and the beginning of address block `mmhub_dagbdec`. The body is a flat list of C preprocessor macros that define bit shifts and masks for hardware register fields. There are no functions, types, data objects, inline helpers, runtime branches, or direct hardware accesses in this chunk.

## APIs Exposed

The public API is entirely macro-based. For each register field, the header exports:

- `<REGISTER>__<FIELD>__SHIFT`: the field start bit, expressed as a hexadecimal integer.
- `<REGISTER>__<FIELD>_MASK`: the field mask, usually a 32-bit hexadecimal literal with an `L` suffix.

Consumers are expected to combine these definitions with register addresses from companion headers, commonly by shifting values into place and masking or extracting fields. The macros are not self-contained read/write APIs; they only provide bit layout constants.

Major register groups visible in this chunk:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client virtual-channel, TLB-credit checking, urgency, max/min bandwidth, and outstanding-request limiter fields.
- `DAGB0_RD_*`: read-side arbitration/control fields, including client and VC bandwidth windows, IO/GMI priority overrides, address DAGB enable/jump settings, clock-gating controls, per-client max burst and lazy timer tables, VC controls, TLB/return credits, pending-state bitmaps, and no-allocate overrides.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: write client fields mirroring the read client pattern.
- `DAGB0_WR_*`: write-side control, IO/GMI overrides, address/data DAGB settings, clock controls, per-client address/data burst and timer tables, VC controls, TLB/data/misc credits, FIFO credit controls, write pending-state bitmaps, GPU snoop overrides, and no-allocate overrides.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: general DAGB delay, bandwidth initialization, busy override, swap, parity, and fine-grained clock-gating related field constants.
- Status/performance groups: `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_RD_CREDITS_FULL`, `DAGB0_WR_CREDITS_FULL`, `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- `DAGB0_L1TLB_REG_RW` and `DAGB0_RESERVE1` through `DAGB0_RESERVE4`: L1 TLB register read/write control and reserved full-width fields.
- `DAGB0_SDP_*`: SDP read bandwidth control, priority overrides, read/write priority maps, client-to-SDP VC maps, enable/credits/tag reserve/VC credit reserve controls, error status, request control, misc controls, arbitration controls, fatal error control/clear/status, and the beginning of SDP clock-gating control.

## Control Flow

There is no executable control flow. Inclusion is controlled only by the standard header guard:

- Lines 22-23 start `_mmhub_3_0_0_SH_MASK_HEADER`.
- The matching guard close is outside this chunk, so later chunks must confirm the file terminates normally.

Semantically, downstream control flow may depend on these macros when driver code configures MMHUB registers, polls pending/status bits, or decodes fatal error status. That behavior is not present in this source slice.

## State Represented

The macros model hardware register state for `DAGB0` in the MMHUB DAGB decoder block:

- Client scheduling state: virtual channel assignment, urgent high/low thresholds, bandwidth limits, OSD limiters, and max outstanding settings for 24 read clients and 24 write clients.
- Arbitration and priority state: round-robin flags, priority override entries, common priority fields, VC priority tables, and read/write switching controls.
- Credit state: TLB credits, VC return credits, storage pool credits, write data credits, atomic credits, FIFO pool credits, SDP response credits, tag reserve values, and VC credit reservations.
- Clock/power state: read, write, L1TLB, and SDP clock-gating delay/hysteresis/busy override fields.
- Pending/busy state: full-width pending bitmaps for read and write client pipelines, FIFO empty/full fields, credit-full fields, and request-blocked/error-busy bits.
- Error/diagnostic state: SDP response status and parity/fatal interrupt controls, fatal error address/tag/VF/operation attributes, and performance counter select/trigger/enable/clear fields.
- Override state: no-allocate, GPU snoop, request pass posted-write, request chaining, and busy override fields.

The file does not allocate or mutate software state. State names correspond to hardware bitfields that other code may read or write.

## Dependencies

This chunk has no `#include` directives and depends only on the C preprocessor. Practical dependencies are external:

- Companion register offset/address headers are needed to know which MMIO register each mask applies to.
- AMDGPU register access helpers are needed to use these masks safely in driver code.
- The surrounding generated header format is assumed by any scripts or code that parse names ending in `__SHIFT` and `_MASK`.

The macros use long integer suffixes (`L`) for masks, which is consistent with surrounding AMD register headers but can matter for type promotion in consumers.

## Risks and Edge Cases

- This is generated hardware-description data. A single incorrect mask or shift silently corrupts MMIO programming or status decoding.
- Many groups are highly repetitive (`RDCLI*`, `WRCLI*`, VC controls, per-client burst/timer tables). Manual edits are high risk because copy/paste errors are hard to detect in review.
- Full-width masks such as `0xFFFFFFFFL` expose whole-register bitmaps. Consumers must not assume every bit maps to a valid implemented client unless the matching hardware documentation or address header confirms it.
- Reserved fields such as `DAGB0_RESERVE*` should be treated conservatively by consumers; writing reserved bits can be unsafe even though the mask is full width.
- Several control bits have hardware-side side effects by name, including `CLEAR`, `CLEAR_ALL`, `BUSY_OVERRIDE`, `BLOCK_REQUESTS`, fatal-error clear/status fields, parity checks, and clock-gating disable/override fields. This header does not document sequencing requirements.
- The chunk boundary splits an active register definition, so line-range-local analysis cannot treat `DAGB0_SDP_CGTT_CLK_CTRL` as complete.

## Unresolved Cross-Chunk References

- `DAGB0_SDP_CGTT_CLK_CTRL` starts at line 2372 and is incomplete in this chunk. Lines 2373-2378 include shift definitions and only `ON_DELAY_MASK`; the remaining masks continue after line 2378.
- The closing `#endif` for `_mmhub_3_0_0_SH_MASK_HEADER` is outside this chunk.
- Register addresses, reset defaults, enumerated field meanings, and all users of these macros are outside this chunk, likely in companion MMHUB register headers and AMDGPU MMHUB initialization/error-handling code.


### chunk_72c132872458_0002 lines 2379-4762

# Chunk Research: chunk_72c132872458_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`  
Line range: 2379-4762

## Scope

This chunk is a generated-style AMD MMHUB 3.0.0 register bitfield header slice. It contains preprocessor constants only: `#define` symbols for field shifts and masks, organized by register-name comments and address-block comments. There are no functions, structs, enums, or executable statements in the chunk.

The range starts inside the `DAGB0_SDP_CGTT_CLK_CTRL` register group, after its shift definitions and first mask definition. It then covers `DAGB0_SDP_LATENCY_SAMPLING`, most of the `DAGB1` read, SDP, status, debug, and performance-counter masks, all visible `mmhub_pctldec` power/control masks, small L1 TLB performance/status blocks, most visible `MM_ATC_L2` and `MMUTCL2_FFBM` masks, and the beginning of the `mmhub_mmutcl2_mmvml2pfdec` `MMVM_L2_*` masks. The range ends inside `MMVM_L2_CNTL3`, before the rest of that register's shift and mask constants.

## APIs And Entry Points

The public API exposed by this chunk is the C preprocessor symbol namespace used by AMDGPU register programming code:

- Every complete register group follows the local convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Shift constants are small bit offsets, usually written in hexadecimal.
- Mask constants are 32-bit register masks with an `L` suffix, including full-register fields such as `0xFFFFFFFFL`.
- Register groups are announced by `//REGISTER_NAME` comments; address-block boundaries use comments such as `// addressBlock: mmhub_pctldec`.

Major API families in this chunk:

- `DAGB0_SDP_*`: tail masks for SDP clock gating and latency sampling selectors for DRAM, GMI, IO, read, write, atomic, and virtual-channel samplers.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: per-read-client virtual-channel, TLB-credit, urgency, max/min bandwidth, OSD limiter, and max OSD field definitions. These 24 clients share the same field layout.
- `DAGB1_RD_*`: read-side global controls for bandwidth windows, priority overrides for IO/GMI paths, DAGB addressing, clock gating, per-client max burst/lazy timers, virtual-channel control, TLB credits, read-return credits, pending/busy vectors, no-allocate overrides, delay injection, FIFO/credit status, and performance counters.
- `DAGB1_SDP_*`: SDP bandwidth, priority override, VC mapping, enable, tag/credit reserves, error status, request controls, miscellaneous link/fifo controls, arbitration controls, clock gating, and latency sampling.
- `PCTL_*`: power-control, deep-sleep, register-save, RENG RAM/execute, status, performance-counter, and reserved debug fields under the `mmhub_pctldec` address block.
- `MMMC_VM_MX_L1_*`: L1 TLB status and performance-counter field masks.
- `MM_ATC_L2_*`: ATC L2 cache control, cache data, status, clock/memory power, SDP port, and transaction limit fields.
- `MMUTCL2_FFBM_*`: fixed framebuffer mapping configuration, access, address, data, invalidate request, and invalidate response fields.
- `MMVM_L2_CNTL`, `MMVM_L2_CNTL2`, and the first shifts of `MMVM_L2_CNTL3`: virtual-memory L2 cache enable, invalidation, cache sizing, endian, identity, and update control fields.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is simple preprocessor substitution: downstream C code includes this header and uses the constants to compose, mask, shift, read, or write MMHUB hardware registers.

The effective flow for consumers is normally:

1. Select a register address symbol from the companion register-offset header.
2. Use this header's `REGISTER__FIELD_MASK` to clear or test a bitfield.
3. Use `REGISTER__FIELD__SHIFT` to position a value before combining it with other fields.
4. Pass the resulting word to AMDGPU register access helpers such as read-modify-write macros or direct MMIO write paths outside this file.

The visible grouping order is significant for human and generated-header maintenance, but the C preprocessor does not enforce ordering between unrelated macros. Duplicate macro names would be a compile-time/preprocessor problem; this chunk does not define functions that could branch or call across groups.

## State And Side Effects

This chunk has no local mutable state and no direct side effects. Its state model is declarative:

- Each macro encodes a fixed hardware register bit layout for MMHUB 3.0.0.
- Read-client groups use repeated layouts, which creates an implicit array-like model over clients 0-23 even though the header exposes flat macro names.
- VC, TLB, pending, FIFO, perf counter, parity, deep-sleep, register-save, RENG, ATC L2, and MMVM L2 fields represent hardware state that is read or written elsewhere.
- Full-register masks such as `DAGB1_RDCLI_ASK_PENDING__BUSY_MASK`, `DAGB1_RDCLI_NOALLOC_OVERRIDE__ENABLE_MASK`, `PCTL_SLICE*_CFG_DAGB_*BUSY__DB_LNCFG_MASK`, and `*_RAM_DATA__RENG_RAM_DATA_MASK` describe register fields spanning all 32 bits.

Some fields are control-like and likely affect hardware behavior when written by callers, including `*_ENABLE`, `*_CLEAR`, `*_BUSY_OVERRIDE`, `*_LS_DISABLE`, `*_INTERRUPT_ON_FATAL`, `*_INVALIDATE_*`, `*_RENG_EXECUTE_NOW`, `PCTL_CTRL__PG_ENABLE`, and deep-sleep override/ignore masks. Others are status-like and typically read by callers, including pending masks, FIFO empty/full masks, `PCTL_STATUS`, `MMMC_VM_MX_L1_TLB*_STATUS`, `MM_ATC_L2_STATUS`, and invalidate response fields.

## Dependencies

This chunk depends on the surrounding AMDGPU register header ecosystem:

- Companion offset/address headers define the actual register addresses for names whose fields are defined here.
- Driver code must include this header before using these `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- AMDGPU register access helpers outside this file provide the read/write operations; this header only supplies numeric constants.
- Hardware documentation or generated register databases are the source of truth for whether each mask and shift is correct for MMHUB 3.0.0.
- Adjacent chunks in the same file provide complete groups that are split at the line boundaries here, notably `DAGB0_SDP_CGTT_CLK_CTRL` before this range and `MMVM_L2_CNTL3` after this range.

The header also relies on standard C preprocessor rules. Values with the `L` suffix are long integer constants; consumers should use unsigned or sufficiently wide integer types when combining high-bit masks such as `0x80000000L`.

## Risks And Edge Cases

- The chunk boundary starts in the middle of `DAGB0_SDP_CGTT_CLK_CTRL`; lines 2379-2382 only show four mask definitions, while the matching shifts and `ON_DELAY_MASK` are in the previous chunk.
- The chunk boundary ends in the middle of `MMVM_L2_CNTL3`; only the first six shift definitions are visible here, while later shifts and all masks for this register are in the following chunk.
- Repeated groups such as `DAGB1_RDCLI0` through `DAGB1_RDCLI23` are mechanically similar. A single wrong copied shift or mask would compile cleanly but program the wrong bits for only one client.
- High-bit masks use signed-looking `long` constants on platforms where `long` may be 32 bits. Kernel code usually handles these constants in unsigned register words, but careless arithmetic or comparisons could sign-extend values.
- Several fields are single-bit write-control fields (`CLEAR`, `ENABLE`, `REQ`, `INVALIDATE`, `RENG_EXECUTE_NOW`, `BUSY_OVERRIDE`). A consumer that writes a whole register without preserving reserved or unrelated fields could trigger hardware side effects.
- Reserved groups such as `DAGB1_RESERVE*` and `PCTL_RESERVED_*` expose masks but do not document semantic meaning. Driver code should avoid treating them as stable feature controls without hardware guidance.
- Power, deep-sleep, clock-gating, parity, fatal-error, and invalidate fields have ordering and polling requirements that are not represented in this header. Correct usage depends on external sequences in the driver or firmware documentation.
- Status/pending masks such as the `DAGB1_RDCLI_*_PENDING` busy vectors are full-width bitmaps; consumers must know the client-bit mapping from companion documentation or nearby address/register definitions.

## Unresolved Cross-Chunk References

- `DAGB0_SDP_CGTT_CLK_CTRL` begins before line 2379. The `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_DISABLE`, and `BUSY_OVERRIDE` shift definitions, plus `ON_DELAY_MASK`, are outside this chunk.
- Earlier chunks likely contain the rest of `DAGB0`, including read/write client, error, SDP, and related address-block definitions needed to compare `DAGB0` and `DAGB1` symmetry.
- Register address definitions for all groups in this report are not in this chunk; they must be resolved from companion `*_d.h` or similar AMDGPU ASIC register headers.
- Consumers that use these constants are outside this file, so this chunk alone cannot show the actual initialization, clock-gating, power-management, TLB, ATC, or invalidate sequences.
- The `mmhub_pctldec`, `mmhub_l1tlb_mmutcl1pfdec`, `mmhub_l1tlb_mmutcl1pldec`, `mmhub_l1tlb_mmutcl1prdec`, `mmhub_mmutcl2_mmatcl2dec`, and `mmhub_mmutcl2_mmvml2pfdec` address blocks are only partially represented in this range.
- `MMVM_L2_CNTL3` continues after line 4762 with additional shifts and all masks, including force-miss, effective-size, associativity, and update masks needed for complete use of that register.


### chunk_e0e5ba442fde_0003 lines 4763-7208

# Chunk Research: chunk_e0e5ba442fde_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 4763-7208

## Scope And Role

This chunk is a generated AMDGPU ASIC register bitfield header segment for MMHUB 3.0.0. It exposes C preprocessor constants, not executable functions: every visible API is a `#define` naming a register field shift or mask. Driver code elsewhere includes this header and combines these constants with register address headers and AMDGPU register helper macros to compose or decode MMHUB/MMVM/MMUTCL2 register values.

The range begins in the middle of the `MMVM_L2_CNTL3` register definition and ends in the middle of `MMUTCL2_HARVEST_BYPASS_GROUPS`, so both edge registers depend on adjacent chunks for complete field coverage.

## API Surface

The exported API in this chunk is the macro namespace for register fields:

- `MMVM_*__*__SHIFT` and `MMVM_*__*_MASK` macros for MMVM L2 control, status, protection-fault, context, invalidate-engine, address-range, page-table, and per-PF/VF fragment-size registers.
- `MMMC_VM_*__*__SHIFT` and `MMMC_VM_*__*_MASK` macros for MMVM/MMC-facing performance counters, VF framebuffer size/offset windows, default system aperture, steering, cacheable/local address apertures, APT control, local framebuffer locking, and no-allocate policy.
- `MMUTCL2_*__*__SHIFT` and `MMUTCL2_*__*_MASK` macros for UTCL2 credit safety, performance counters, clock-gating controls, busy controls, and the partial harvest-bypass-groups register.
- `MMVML2_*__*__SHIFT` and `MMVML2_*__*_MASK` macros for walker and interrupt credit-safety controls.

The constants follow the common generated register-header contract: `SHIFT` gives the least-significant bit position and `MASK` gives the already-shifted bit mask. Callers must shift values before applying masks, usually through existing AMDGPU field macros rather than open-coded arithmetic.

## Register Families Covered

Initial MMVM L2 fields include:

- L2 cache/status reporting: `MMVM_L2_STATUS` reports L2 busy state, context-domain busy bits, and PTE/PDE parity-error findings.
- Dummy page fault handling: `MMVM_DUMMY_PAGE_FAULT_CNTL`, `MMVM_DUMMY_PAGE_FAULT_ADDR_LO32`, and `MMVM_DUMMY_PAGE_FAULT_ADDR_HI32` control and identify dummy-page fault matching.
- Invalidate control: `MMVM_INVALIDATE_CNTL` exposes PRI alternation and max outstanding invalidate-register controls.
- Protection fault configuration/status: `MMVM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, `MM_CNTL4`, `STATUS`, fault address, and default physical address registers define interrupt/default behavior, no-retry/retry fault policies, CID/VMID/VF status extraction, and fault-address fields.
- Identity aperture and physical offset fields for L2 context identity mappings.
- L2 control extensions: `MMVM_L2_CNTL4`, group real-time class assignment, bank-select reserved CIDs, cache parity control, clock-gating controls, `MMVM_L2_CNTL5`, global control, busy control, PTE cache dump controls, bank-select masks, and credit-safety knobs.

The `mmhub_mmutcl2_mmvml2vcdec` address block then dominates the chunk:

- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL` define repeated per-VM-context controls: context enable, page-table depth and block size, retry behavior, and per-fault interrupt/default-enable bits for range, dummy page, PDE0, valid, read, write, and execute faults.
- `MMVM_CONTEXTS_DISABLE` provides one disable bit per context 0-15.
- `MMVM_INVALIDATE_ENG0_SEM` through `ENG17_SEM` expose per-engine semaphore fields.
- `MMVM_INVALIDATE_ENG0_REQ` through `ENG17_REQ` define per-engine invalidation request bits: per-VMID invalidation, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault status clearing, logging, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG0_ACK` through `ENG17_ACK` expose per-VMID acknowledge bits and semaphore acknowledge.
- `MMVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `ENG17_ADDR_RANGE_*` define low/high logical page address ranges used with targeted invalidations.
- `MMVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `CONTEXT15_PAGE_TABLE_BASE_ADDR_*`, plus corresponding `START_ADDR_*` and `END_ADDR_*`, expose per-context page-directory base and valid virtual page range fields.
- `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `MMVM_L2_CONTEXT0_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` through `CONTEXT15_*` define PF/VF PTE fragment-size fields for PTE cache behavior.

Later address blocks are shorter:

- `mmhub_mmutcl2_mmvml2pldec`: `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG` and `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG` define perf selection, selection end, mode, enable, and clear fields; result-control registers select counters and define start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- `mmhub_mmutcl2_mmvml2prdec`: performance counter low/high result fields, including low counter bits, high counter bits, and compare value fields for `MMMC_VM_L2_PERFCOUNTER_*` and `MMUTCL2_PERFCOUNTER_*`.
- `mmhub_mmutcl2_mmvmsharedhvdec`: `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF15` define per-virtual-function framebuffer size and offset fields.
- `mmhub_mmutcl2_mmvmsharedpfdec`: shared PF decode controls for framebuffer offset, system aperture default address, steering, memory power light-sleep timing, cacheable DRAM and local sysmem apertures, APT behavior, local framebuffer aperture and lock, UTCL2 clock/busy controls, framebuffer no-allocate policy, and the start of harvest bypass groups.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time name binding:

1. A C source includes this header, usually together with matching offset/register-address headers.
2. The preprocessor expands the selected field `SHIFT` and `MASK` constants.
3. Driver helper macros use those constants to set, clear, extract, or compare hardware register fields.
4. Hardware behavior changes when the resulting register values are written by code outside this header.

The repeated context and invalidate-engine blocks make implicit control patterns visible: driver code is expected to program the same field layout across contexts 0-15 and invalidate engines 0-17, often by selecting indexed register addresses from companion headers and applying these shared field semantics.

## State Model

This header stores no software state. It describes hardware state layout:

- Fault state: protection fault status, logical fault address, default physical fallback address, retry/no-retry interrupt enablement, client/VF/VMID fields, and "more faults" status.
- Translation/cache state: L2 cache control, parity control, PTE/PDE cache dump controls, bank selection, PTE cache fragment sizes, and context page-table base/start/end apertures.
- Invalidation state: per-engine semaphores, request bits, acknowledge bits, and optional address ranges.
- Virtualization state: per-context enable/default fault policies and per-VF framebuffer size/offset mappings.
- Power/performance state: clock-gating delay/hysteresis fields, busy override/always-busy fields, memory light-sleep setup/hold, and performance counter configuration/result fields.
- Aperture/address state: system aperture default address, cacheable/local memory ranges, local framebuffer ranges and lock control.

Because the constants are literal masks and shifts, stale or mismatched values would directly corrupt hardware register programming without compiler-level type checking.

## Dependencies

Visible dependencies are structural rather than include-based:

- Companion register address headers are required to turn these field masks into actual MMIO register accesses.
- AMDGPU register access helpers are expected to consume the `__SHIFT` and `__MASK` naming convention.
- Hardware documentation or generated register databases are the real source of truth for bit positions and meanings.
- The file-wide include guard, license, generator provenance, and earlier/later register families live outside this chunk.

The visible `addressBlock` comments identify hardware decode groups and should align with matching address definitions in nearby `mmhub_3_0_0_*` headers.

## Risks

- Edge incompleteness: line 4763 starts after the `MMVM_L2_CNTL3` comment and earlier field shifts; line 7208 contains only the `MMUTCL2_HARVEST_BYPASS_GROUPS__BYPASS_GROUPS__SHIFT` macro while its mask appears in the next line outside this chunk.
- Repetition risk: context, invalidate-engine, and VF blocks are highly repetitive. A single generated off-by-one bit position or copy/paste mismatch would affect multiple VM contexts, invalidate engines, or virtual functions.
- Width risk: many fields use full-width masks such as `0xFFFFFFFFL` and split low/high address fields. Callers must use appropriate integer widths and combine high/low pieces correctly.
- Hardware coupling risk: macros such as fault policy defaults, retry behavior, cache invalidation type, and aperture controls encode hardware behavior with no semantic validation in C.
- Naming-contract risk: downstream code likely derives field names by convention; renaming or changing the `REGISTER__FIELD_{SHIFT,MASK}` pattern would break compile-time consumers.
- Partial-range research risk: field meaning is inferred from names only; detailed behavioral semantics require cross-checking generated register documentation and the code that writes these fields.

## Unresolved Cross-Chunk References

- `MMVM_L2_CNTL3` is partially defined before line 4763. The full register block, including its comment and earlier shift definitions, belongs to the previous chunk.
- `MMUTCL2_HARVEST_BYPASS_GROUPS` continues after line 7208 with at least its mask macro; the following `MMUTCL2_GROUP_RET_FAULT_STATUS` block is outside this chunk.
- File-level consumers that include this header and actual MMIO programming sites are outside this chunk, so no concrete call sites are visible here.
- The header guard and any top-level generated-file metadata are outside this line range.


### chunk_cf620872d40e_0004 lines 7209-7478

# Chunk Research: chunk_cf620872d40e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 7209-7478

## Scope Overview

This chunk is the final section of the generated AMD MMHUB 3.0.0 shift/mask header. It contains only preprocessor constants: register field shift values and register field masks for late MMUTCL2/MMMC/MM_ATC_L2/MML2TLB register blocks, followed by the closing `#endif` for the header guard opened near the top of the file.

The visible address blocks are:

- Tail of a previous MMUTCL2 block: `MMUTCL2_HARVEST_BYPASS_GROUPS` mask and `MMUTCL2_GROUP_RET_FAULT_STATUS`.
- `mmhub_mmutcl2_mmvmsharedvcdec`: framebuffer, AGP, system aperture, and L1 TLB control fields.
- `mmhub_mmutcl2_mmatcl2pfcntrdec`: ATC L2 performance counter result low/high fields.
- `mmhub_mmutcl2_mmatcl2pfcntldec`: ATC L2 performance counter control fields.
- `mmhub_mmutcl2_mmvml2pspdec`: VMID translation bypass, default translation fault response, and FFBM enable fields.
- `mmhub_mmutcl2_mml2tlbpspdec`: GPUVA VMID translation assist enable.
- `mmhub_mmutcl2_mmatcl2pspdec`: ATC L2 pseudo-IOV mode enable.
- `mmhub_mmutcl2_mml2tlbpfdec`: L2 TLB status, TMZ, translation-assist request/response, and credit safety fields.
- `mmhub_mmutcl2_mml2tlbpldec`: MML2TLB performance counter configuration/control fields.
- `mmhub_mmutcl2_mml2tlbprdec`: MML2TLB performance counter result low/high fields.

## APIs and Contracts

The chunk exposes C preprocessor field constants named in the AMD register-header convention:

- `REG__FIELD__SHIFT` gives the bit offset for a field.
- `REG__FIELD_MASK` gives the aligned bit mask for that field.

These constants are not functions, but they form a compile-time API for AMDGPU register helper macros such as `REG_SET_FIELD(value, REG, FIELD, field_val)` and `REG_GET_FIELD(value, REG, FIELD)`, which concatenate `REG`, `FIELD`, `__SHIFT`, and `_MASK` tokens. A caller must pass the register base name, such as `MMMC_VM_MX_L1_TLB_CNTL`, and field name, such as `ENABLE_L1_TLB`; the helper depends on both matching definitions existing in this header.

Important register contracts in this chunk include:

- Aperture and address range fields:
  - `MMMC_VM_FB_LOCATION_BASE__FB_BASE` and `MMMC_VM_FB_LOCATION_TOP__FB_TOP` occupy bits 23:0.
  - `MMMC_VM_AGP_TOP`, `MMMC_VM_AGP_BOT`, and `MMMC_VM_AGP_BASE` also expose 24-bit fields.
  - `MMMC_VM_SYSTEM_APERTURE_LOW_ADDR__LOGICAL_ADDR` and `MMMC_VM_SYSTEM_APERTURE_HIGH_ADDR__LOGICAL_ADDR` expose 30-bit fields.
- L1 TLB control:
  - `MMMC_VM_MX_L1_TLB_CNTL` defines enable, system access mode, unmapped aperture behavior, advanced driver model, ECO bits, and memory type (`MTYPE`) fields.
- Performance counters:
  - `MM_ATC_L2_PERFCOUNTER0_CFG` and `MM_ATC_L2_PERFCOUNTER1_CFG` share `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields.
  - `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG` share the same counter-control field layout.
  - Both ATC L2 and MML2TLB result-control registers provide counter select, start/stop trigger, enable-any, clear-all, and stop-on-saturate fields.
  - Counter result `*_LO` registers are full 32-bit values, while `*_HI` registers split bits 15:0 as `COUNTER_HI` and bits 31:16 as `COMPARE_VALUE`.
- Translation and fault behavior:
  - `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` splits the low 16 VMID bits for translation bypass and the high 16 bits for GPA mode.
  - `MMUTC_TRANSLATION_FAULT_CNTL0/1` define default physical page address low/high and default IO/SPA/SNOOP attributes.
  - `MMUTCL2_FFBM_ENABLE_CNTL` exposes a single `ENABLE_FFBM` bit.
- GPUVA VMID translation assist:
  - Control has a single enable bit.
  - Request low is a 32-bit address low part; request high packs address high bits, VMID, VFID, VF, GPA mode, read/write/execute permissions, client ID, and request strobe.
  - Response low is a 32-bit address low part; response high packs address high bits, permissions, fragment size, snoop/SPA/IO/TMZ attributes, no-PTE, memory type, memlog, NACK, LLC no-allocate, and ACK.
- Status and safety:
  - `MML2TLB_TLB0_STATUS` has busy, parity-error, and aperture-fault status bits.
  - `MML2TLB_TMZ_CNTL` exposes a single TMZ modulation bit.
  - `MMUTCL2_L2TLB_CREDIT_SAFETY_FETCH_RDREQ` exposes a 10-bit credit value and a write bit.

## Control Flow

There is no executable control flow in the chunk. Preprocessor handling is limited to constant definition and the final `#endif`.

At compile time, including `mmhub_3_0_0_sh_mask.h` makes these constants available to C sources. Downstream control flow appears in users such as `amdgpu/mmhub_v3_0.c`, where MMHUB initialization reads a register, applies fields with `REG_SET_FIELD`, and writes the register back. For example, the L1 TLB setup path programs `MMMC_VM_MX_L1_TLB_CNTL` fields to enable the L1 TLB, select system access mode, enable the advanced driver model, clear ECO bits, and set `MTYPE`; the GART disable path clears `ENABLE_L1_TLB` and `ENABLE_ADVANCED_DRIVER_MODEL`.

## State and Data

This chunk describes hardware register state, not software-owned data structures. The state modeled here includes:

- Memory aperture base/top values for framebuffer and AGP address windows.
- System aperture low/high logical addresses.
- L1 TLB enablement and memory-type policy.
- ATC L2 and MML2TLB performance counter configuration, counter result, trigger, clear, and saturation behavior.
- Per-VMID translation bypass and GPA mode bitmaps.
- Translation fault default physical address and attribute state.
- GPUVA VMID translation assist request/response mailboxes.
- L2 TLB status flags and credit-safety control.

All values are 32-bit register-field constants with `L` suffixes. Multi-register values, such as addresses split into low/high registers or counter results split into low/high words, must be assembled by callers using the sibling offset/default headers and the hardware programming sequence outside this chunk.

## Dependencies

Direct dependencies are minimal because this is a generated header section:

- The enclosing include guard `_mmhub_3_0_0_SH_MASK_HEADER` is opened earlier in the file and closed by the final `#endif` in this chunk.
- Register offsets are not defined here. They are provided by sibling files such as `mmhub_3_0_0_offset.h`, which defines names like `regMMMC_VM_MX_L1_TLB_CNTL`, `regMM_ATC_L2_PERFCOUNTER0_CFG`, `regMMUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_HI`, and `regMML2TLB_PERFCOUNTER_RSLT_CNTL`.
- Reset/default values are not defined here. They are expected from generated default headers when needed.
- Consumers rely on helper macros in AMDGPU headers, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- The only in-tree direct include found for this exact header is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c`; other MMHUB versions carry parallel generated mask headers with similar names and layouts.

## Risks and Edge Cases

- Because helper macros build symbol names by token concatenation, any typo or mismatch between register/field spellings in code and this header becomes a compile-time failure.
- The masks do not enforce valid semantic ranges for field values. `REG_SET_FIELD` masks after shifting, so oversized field values can be silently truncated to the field width.
- The meaning of many fields is hardware-defined and not documented in this chunk. Names such as `GPA`, `NACK`, `MEMLOG`, `FFBM`, `TMZ_MODULATION`, and `MTYPE` require hardware documentation or surrounding driver code to interpret correctly.
- Address fields are split and partially masked. Callers must apply the correct hardware granularity and shifting rules before writing address base/top/default registers.
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK` is `0x00003800L` for MMHUB 3.0.0, while newer generated MMHUB headers may define different widths. Cross-version code must include the correct ASIC-specific mask header.
- Status fields such as `MML2TLB_TLB0_STATUS__FOUND_PARITY_ERRORS` and `FOUND_APERTURE_FAULTS` expose bits but do not indicate clear-on-read, write-one-to-clear, or sticky behavior here.
- The final `#endif` makes this chunk structurally coupled to the beginning of the file. Removing or moving it would break the whole header guard, not just this register block.

## Unresolved Cross-Chunk References

- The beginning of `MMUTCL2_HARVEST_BYPASS_GROUPS` appears before line 7209; this chunk only contains its mask line, so the matching `__SHIFT` definition is in the previous chunk.
- The header guard declaration and all earlier address blocks are outside this chunk.
- Register offsets and base indices are in `mmhub_3_0_0_offset.h`, not in this chunk.
- Default values are in separate generated default headers, not in this chunk.
- Behavioral initialization, suspend/resume, GART enable/disable, and performance-counter usage are in AMDGPU C sources, primarily `mmhub_v3_0.c` for this exact header.
- Hardware semantics for PSP-decoded blocks, pseudo-IOV mode, FFBM, GPUVA VMID translation assist protocol, credit safety writes, and fault defaults are not defined by the mask constants themselves.

