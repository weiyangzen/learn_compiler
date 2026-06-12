# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c9775a1a0eab_0001: lines 1-2378
- chunk_ca8df1d87d2e_0002: lines 2379-4758
- chunk_561d6825268f_0003: lines 4759-7201
- chunk_0efe4c6eb1ab_0004: lines 7202-7228

## Synthesized Findings

### chunk_c9775a1a0eab_0001 lines 1-2378

# Chunk Research: chunk_c9775a1a0eab_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening slice of the generated MMHUB 3.0.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_3_0_2_SH_MASK_HEADER` include guard, and defines field-position macros for the `mmhub_dagbdec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible register fields cover the complete `DAGB0` read-client group, the complete `DAGB0` write-client group, DAGB0 shared status/performance/SDP/error-control blocks, and then stops inside `DAGB0_FATAL_ERROR_STATUS4`. The chunk does not close the include guard and is not a standalone complete header.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the bit offset for a field inside a 32-bit register value.
- `_MASK` constants define the field bitmask, usually with an `L` suffix and frequently spanning full 32-bit words for bitmap-style registers.
- In this requested range there are 2,175 visible `#define` lines: 1,088 `__SHIFT` definitions, 1,086 `_MASK` definitions, and the include-guard macro. The shift/mask count differs because the line range ends before all masks for `DAGB0_FATAL_ERROR_STATUS4` are visible.

Major visible register families include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: per-read-client virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth limiters, OSD limiter enable, and max OSD fields. These 24 clients share the same field layout.
- `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, and `DAGB0_RD_GMI_CNTL`: read-side bandwidth windowing, VC round-robin, shared VC count, and priority override fields for IO/GMI clients.
- `DAGB0_RD_ADDR_DAGB`, read clock-gating controls, max-burst/lazy-timer tables for clients 0-23, VC credit controls, TLB credits, read-return credits, pending-status bitmaps, and no-allocate override bitmaps.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: per-write-client fields mirroring the read-client layout.
- `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, and `DAGB0_WR_GMI_CNTL`: write-side bandwidth windowing, VC round-robin, update control, and priority override fields.
- `DAGB0_WR_ADDR_DAGB` and `DAGB0_WR_DATA_DAGB`: separate write address/data DAGB controls, max-burst tables, and lazy-timer tables for clients 0-23.
- `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, IO/GMI VC controls, write TLB credits, write data/misc credits, data FIFO credit controls, atomic FIFO credit controls, pending-status bitmaps, GPU snoop override, and no-allocate override fields.
- DAGB0 common/debug blocks: delay injection, misc control, busy overrides, parity controls, FIFO empty/full bitmaps, read/write credit-full bitmaps, performance counters, L1TLB register read/write controls, and reserved registers.
- `DAGB0_SDP_*`: SDP read bandwidth control, priority overrides, read/write VC priority maps, client-to-SDP VC maps, enable bit, credit/tag/VCC/VCD reserve fields, error status, request-control overrides, always-on/misc settings, and arbitration controls.
- `DAGB0_FATAL_ERROR_*`: fatal error filter, clear, and status fields for validity, client ID, address fragments, tags, VF metadata, operation metadata, snoop/invalidate/NACK flags, and the beginning of priority/chain/full/drop/no-allocate status.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by AMDGPU register-access helpers.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes `mmhub_3_0_2_offset.h` and this `mmhub_3_0_2_sh_mask.h` file.
2. Driver code references register names through helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.
3. Those helpers token-paste a register and field name into the generated `__SHIFT` and `_MASK` macro names from this header.
4. The resulting bit operations build or decode values that are passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and offset variants.

This chunk therefore affects driver behavior indirectly. Incorrect masks or shifts would cause later MMHUB programming and status decoding to touch the wrong bits while still compiling successfully.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware MMIO registers in MMHUB DAGB0.
- Consumer state affected through these definitions includes read/write client virtual-channel assignment, bandwidth throttling, OSD limits, TLB and FIFO credits, pending/busy state reporting, GPU snoop/no-allocate override controls, SDP request behavior, clock-gating controls, performance counters, parity/error handling, and fatal error reporting.
- Full-width bitmap masks such as pending-status and override fields represent per-client or per-lane state in one 32-bit register.
- Repeated client and VC blocks are part of the generated hardware ABI. Their order and naming are not executable, but token-pasting consumers require exact macro names.

## Dependencies

- Direct in-tree consumer found in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes this header.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h`; it supplies register offsets while this file supplies field positions and masks.
- AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` depend on the generated naming contract.
- `navi10_enum.h` and other ASIC enum/header files provide related field values, client IDs, and enum constants consumed by the same MMHUB implementation.
- Neighbor generated headers such as `mmhub_3_0_1_sh_mask.h`, `mmhub_3_3_0_sh_mask.h`, and older MMHUB headers contain similar DAGB definitions; they are useful for comparison but are separate ASIC contracts.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt MMHUB setup, fault decoding, or diagnostic state.
- Shift and mask macros must remain paired by register and field. The requested range ends mid-register, so local pair-count validation must allow a cross-chunk continuation for `DAGB0_FATAL_ERROR_STATUS4`.
- Repeated client blocks must preserve their client indices. Copying a `DAGB0_RDCLI*` or `DAGB0_WRCLI*` field set to the wrong client number would compile but program the wrong client policy.
- Read and write blocks intentionally share many layouts but are not identical. Write-side definitions add data DAGB, data/atomic FIFO credits, GPU snoop override, and DBUS pending status that do not exist on the read side.
- Some masks are full-width bitmaps, not scalar fields. Treating every mask as a single-field width for validation or documentation would misinterpret pending and override registers.
- The header uses generated macro names as an API. Renames, suffix changes, or style-only normalization can break token-pasting helper macros.
- This chunk opens the include guard but does not close it. Syntax and preprocessor completeness can only be validated against the full file.

## Unresolved Cross-Chunk References

- `DAGB0_FATAL_ERROR_STATUS4` continues after line 2378 with the missing `WADDR_PHASE` and `NOALLOC` masks.
- The next register block, `DAGB0_SDP_CGTT_CLK_CTRL`, starts after this chunk and is not covered here.
- Later chunks contain the rest of the full header, including additional address blocks such as `DAGB1` and the closing `#endif`.
- Numeric register offsets are outside this file and must be reconciled with `mmhub_3_0_2_offset.h`.
- Runtime usage paths beyond the direct include in `mmhub_v3_0_2.c` depend on helper macro expansion and may not reference these generated names as plain text.
- The generator or source database for MMHUB 3.0.2 register definitions is not visible in this chunk, so the authoritative reason for field layout differences across ASIC versions remains external.


### chunk_ca8df1d87d2e_0002 lines 2379-4758

# Chunk Research: chunk_ca8df1d87d2e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`  
Line range: 2379-4758

## Scope

This chunk is a generated AMD MMHUB 3.0.2 shift/mask header slice. It contains preprocessor constants only: register-field `__SHIFT` values and matching bit `MASK` values. There are no functions, structs, enums, local variables, executable statements, or runtime branches.

The requested range contains 2,173 `#define` lines across 193 register names. It starts inside the tail of `DAGB0_FATAL_ERROR_STATUS4`, covers late `DAGB0_SDP` definitions, most of the `DAGB1` read and SDP register-field masks, the `PCTL` block, MM MC L1 TLB status/perf counter fields, and the beginning of MMVM L2 control/protection-fault fields. The range ends inside `MMVM_L2_CNTL4` after two transaction-limit shift definitions.

## API and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU MMIO register helpers and register-table code. Each field normally has two compile-time constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position used when extracting or assembling a field value.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate or update that field.

Visible register groups include:

- Lines 2379-2380: tail of `DAGB0_FATAL_ERROR_STATUS4`, containing only `WADDR_PHASE_MASK` and `NOALLOC_MASK`; the matching shifts and earlier masks are outside this chunk.
- Lines 2381-2424: `DAGB0_SDP_CGTT_CLK_CTRL` and `DAGB0_SDP_LATENCY_SAMPLING`, defining clock-gating delay/hysteresis/override fields and latency sampler selectors for DRAM, GMI, IO, read/write, atomics, and virtual-channel sampling.
- Lines 2425-2928: `DAGB1_RDCLI0` through `DAGB1_RDCLI23`, each with the same read-client layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, high/low urgency thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max outstanding request depth.
- Lines 2929-3218: `DAGB1` read datapath controls: `RD_CNTL`, `RD_IO_CNTL`, `RD_GMI_CNTL`, `RD_ADDR_DAGB`, read clock-gating controls, L1 TLB read clock-gating controls, max-burst and lazy-timer registers for address DAGB channels, virtual-channel controls `RD_VC0_CNTL` through `RD_VC5_CNTL`, IO/GMI VC controls, and miscellaneous control fields.
- Lines 3219-3408: `DAGB1` read credit, pending, override, delay, FIFO, perf counter, L1TLB register access, reserve, and status/control fields. These include read-return credit limits, client pending bitmaps, no-allocate override masks/values, empty/full status, and perf counter selector/enable/clear fields.
- Lines 3409-3687: `DAGB1_SDP` read bandwidth, priority override, read priority, client-to-SDP VC mapping, SDP enable/credits/reserve/error/request/misc/arbiter/clock-gating/latency-sampling fields.
- Lines 3688-4442: address block `mmhub_pctldec`, defining `PCTL_*` control, deep-sleep, power-gating ignore, slice busy/deep-sleep allow, miscellaneous, RENG execution/RAM access, STCTRL save range/exclusion, status, perf counter, and reserved register fields.
- Lines 4443-4475: address block `mmhub_l1tlb_mmvml1pfdec`, defining `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB5_STATUS` with `BUSY` and `PEER_REG_ACTIVE` bits.
- Lines 4476-4535: address block `mmhub_l1tlb_mmvml1pldec`, defining L1 perf counter config fields for counters 0-3 and result control fields.
- Lines 4536-4546: address block `mmhub_l1tlb_mmvml1prdec`, defining L1 perf counter low/high result value masks.
- Lines 4547-4758: start of address block `mmhub_mmutcl2_mmvml2pfdec`, defining MMVM L2 control, invalidation, cache, dummy-page-fault, protection-fault control/status/address/default-address, identity aperture, and initial `MMVM_L2_CNTL4` shift fields.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled by the file-level header guard outside the requested range, and each visible line is declarative preprocessor data.

The generated ordering still conveys hardware structure:

- The range finishes `DAGB0` SDP/fatal-status definitions before moving into a full `DAGB1` read client and SDP slice.
- Repeated `DAGB1_RDCLI<n>` blocks share an identical field layout for 24 read clients, enabling downstream code to program client classes consistently by instance.
- `DAGB1` read controls progress from per-client arbitration and address controls into virtual-channel controls, credit accounting, pending/status bitmaps, performance counters, and SDP policy.
- `PCTL` follows with power/deep-sleep, RENG, save/restore, status, and perf counter field definitions.
- L1 TLB status/perf counter fields appear before MMVM L2 cache, invalidation, and protection-fault fields.

Downstream AMDGPU code supplies the real control flow by selecting this ASIC register map, reading or writing registers by offset from sibling headers, and applying these shifts/masks in register update helpers.

## State and Data Semantics

The macros describe hardware-visible MMIO bit layouts rather than C-owned state. State categories visible in this slice include:

- `DAGB0`/`DAGB1` clock-gating state: on-delay, off-hysteresis, light-sleep assertion hysteresis, light-sleep disable, and busy override bits for SDP, read, and L1TLB-facing blocks.
- `DAGB1` read-client arbitration state: virtual-channel selection, TLB credit checks, urgency thresholds, max/min bandwidth limiters, OSD limiter enablement, and maximum OSD depth for 24 clients.
- `DAGB1` read routing and QoS state: IO/GMI controls, address DAGB per-VC assignment, VC backpressure, timeout/aging behavior, burst and lazy-timer controls, and per-VC maximum OSD limits.
- `DAGB1` credit and pending state: TLB/read-return credits, client pending bitmaps for ask/go/global-send/TLB/OARB/DF/OSD paths, FIFO empty/full indication, credit-full status, and no-allocate override state.
- `DAGB1_SDP` state: bandwidth controls, priority override and per-client priority fields, read-client to SDP VC mapping, enable bits, credit/reserve pools, error status including header fields and fatal/nonfatal flags, request ordering/timeout controls, and arbiter weights/thresholds.
- `PCTL` state: global and in-band deep-sleep control, power-gating ignore masks, per-slice DAGB busy inputs and deep-sleep allow masks, RENG execution and RAM index/data access, save/restore ranges and exclusions, power-controller status, and PCTL perf counter controls/results.
- `MMMC_VM_MX_L1` state: L1 TLB busy/peer register active status and L1 perf counter event-selection/result-control fields.
- `MMVM_L2` state: L2 enablement, identity access mode, fragment sizes, PTE/PDE cache settings, invalidation controls, cache bank/update/force-miss settings, busy/domain status, dummy-page fault address controls, protection-fault defaults, no-retry/retry interrupt masks, active page migration bits, fault status decoding, and logical/physical page address fields.

The numeric masks are part of the hardware ABI. Many full-width address fields use `0xFFFFFFFFL`; high address halves use narrow 4-bit masks; bitmap fields commonly span multiple clients or domains.

## Dependencies

This header slice depends on adjacent generated AMD MMHUB register headers and AMDGPU register-access infrastructure:

- Matching MMHUB 3.0.2 offset definitions, likely in the sibling `mmhub_3_0_2_offset.h`, provide the register addresses for these field masks.
- AMDGPU register helpers combine register offsets with `__SHIFT` and `MASK` constants to build read/modify/write values.
- Runtime MMHUB, VM, memory-controller, power-management, and performance-counter code determines when each register is accessed and what field values are legal for the ASIC.
- Adjacent chunks of this same oversized header are required because this range begins in the middle of `DAGB0_FATAL_ERROR_STATUS4` and ends in the middle of `MMVM_L2_CNTL4`.
- Hardware documentation or generated register databases are needed to interpret enumerated field values such as virtual channel IDs, urgency levels, bandwidth encodings, RENG commands, perf event selectors, cache modes, and protection-fault status codes.

## Risks and Edge Cases

- The chunk boundaries split two logical registers. Line 2379 only contains the last two masks for `DAGB0_FATAL_ERROR_STATUS4`, and line 4758 stops before most `MMVM_L2_CNTL4` masks and later fields.
- Manual edits to generated shifts or masks can compile cleanly while corrupting MMIO access. A wrong mask width or shift can silently alter unrelated hardware fields.
- Repeated `DAGB1_RDCLI0` through `DAGB1_RDCLI23` layouts are easy to confuse. Instance suffixes identify different read clients; copy/paste changes across clients must preserve the suffix and identical field layout.
- Some masks encode packed bitmaps over many clients, VM domains, groups, or status sources. Treating them as single-bit controls would lose information.
- Multi-word address fields are split into low 32-bit and high 4-bit registers. Consumers must combine the correct `LO32` and `HI32` fields and distinguish logical page addresses from physical page addresses or offsets.
- Protection-fault control fields include both default fault enablement and interrupt/crash policy bits. Misprogramming these masks can change retry/no-retry fault reporting, active page migration behavior, or crash-on-fault behavior.
- Perf counter config/result fields are declarative here only. Their actual event semantics and clear/enable timing are not visible in this header slice.
- Clock-gating and deep-sleep fields are hardware timing-sensitive. Values such as delay, hysteresis, and override bits should not be inferred from mask width alone.

## Unresolved Cross-Chunk References

- The preceding chunk is required to complete `DAGB0_FATAL_ERROR_STATUS4`, including `PRI`, `CHAIN`, `FULL`, `DROP`, `WADDR_PHASE`, and `NOALLOC` shift definitions plus earlier masks.
- The previous chunk also contains earlier `DAGB0` read/client/fatal-error context needed to compare `DAGB0` and `DAGB1` layouts.
- The following chunk is required to complete `MMVM_L2_CNTL4`, including the remaining shift definitions and all masks for `L2_CACHE_4K_PARTITION_COUNT`, `VMC_TAP_*`, IFIFO transaction limits, `BPM_CGCGLS_OVERRIDE`, `GC_CH_FGCG_OFF`, and VFIFO controls.
- Later chunks are needed for subsequent MMVM L2 registers such as group real-time class masks, additional invalidation/protection controls, VM context fields, or other MMHUB L2 state not visible here.
- Runtime users are outside this header slice. The merged per-file research should connect these macros to AMDGPU MMHUB initialization, VM fault handling, TLB/cache invalidation, perf counter programming, power/deep-sleep control, and DAGB read-client QoS setup.


### chunk_561d6825268f_0003 lines 4759-7201

# Chunk Research: chunk_561d6825268f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 4759-7201

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.2 register shift/mask header segment. It contains no functions, data objects, branches, loops, or runtime control flow. Its API is the set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants to compose, extract, and update bitfields in MMHUB/MMVM/MMUTCL2 hardware registers. The chunk starts inside the `MMVM_L2_CNTL4` field list and ends inside the `MMMC_VM_MX_L1_TLB_CNTL` field list, so both boundary registers require adjacent chunks for complete field coverage.

## API Surface

The visible constants cover several MMHUB register families:

- L2 control and cache behavior: trailing `MMVM_L2_CNTL4` fields; `MMVM_L2_MM_GROUP_RT_CLASSES`; reserved-client bank selection registers; cache parity controls; L2 CGTT clock and busy controls; `MMVM_L2_CNTL5`; GCR enable/client ID; PTE cache dump controls; L2 bank select masks.
- GPUVA VMID translation-assist registers: request and response low/high address words plus control/result bits such as `CLIENT_ID`, `VMID`, `PERMISSION_FAULT`, `MAPPING_ERROR`, `TRANSACTION_ID`, `ATS_TRANSLATION`, and physical-system-page fields.
- Credit safety registers: `MMUTCL2_CREDIT_SAFETY_GROUP_RET_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_NOCDC`, `MMVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, and `MMVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`.
- `addressBlock: mmhub_mmutcl2_mmvml2vcdec`: virtual-context decode registers for 16 MMVM contexts, 18 invalidate engines, context page table bounds, and per-PF/VF PTE cache fragment size controls.
- `addressBlock: mmhub_mmutcl2_mmvml2pldec`: performance-counter configuration registers for `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, and shared result-control registers.
- `addressBlock: mmhub_mmutcl2_mmvml2prdec`: performance-counter low/high result words for `MMMC_VM_L2_PERFCOUNTER` and `MMUTCL2_PERFCOUNTER`.
- `addressBlock: mmhub_mmutcl2_mmvmsharedhvdec`: per-VF framebuffer size/offset registers `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`.
- `addressBlock: mmhub_mmutcl2_mmvmsharedpfdec`: shared PF aperture, framebuffer, local sysmem, steering, memory power, CGTT, no-allocate, harvest-bypass, and group fault-status registers.
- `addressBlock: mmhub_mmutcl2_mmvmsharedvcdec`: shared VC framebuffer/AGP/system-aperture registers and the beginning of `MMMC_VM_MX_L1_TLB_CNTL`.

## Register Families And Fields

The L2/cache portion defines masks and shifts for:

- Group real-time class membership, with one bit per group from `GROUP_0_RT_CLASS` through `GROUP_31_RT_CLASS`.
- Reserved read/write client IDs and cache invalidation/private/fragment controls in `MMVM_L2_BANK_SELECT_RESERVED_CID` and `MMVM_L2_BANK_SELECT_RESERVED_CID2`.
- Parity checking and forced parity mismatch controls for 4K PTE, bigK PTE, and PDE caches, including forced bank/cache/association selectors.
- Clock-gating and busy behavior through `MMVM_L2_CGTT_CLK_CTRL`, `MMVM_L2_CGTT_BUSY_CTRL`, `MMUTCL2_CGTT_CLK_CTRL`, and `MMUTCL2_CGTT_BUSY_CTRL`.
- Walker and L2 cache behavior in `MMVM_L2_CNTL5`, including smallK fragment size, walker priority client ID, PDE no-allocate/MTYPE controls, and fine-grain clock-gating disable bits.
- PTE cache dump indexing and readback, with `ENABLE`, `READY`, `BANK`, `CACHE`, `ASSOC`, `INDEX`, and `DATA` fields.

The MMVM context-control block repeats the same field layout for `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`. Each context has constants for enabling the context, page-table depth and block size, retry behavior, and default/interrupt handling for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.

The invalidation block repeats across `MMVM_INVALIDATE_ENG0` through `MMVM_INVALIDATE_ENG17`:

- `*_SEM` exposes a single `SEMAPHORE` bit.
- `*_REQ` exposes per-VMID invalidation request bits, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidation selectors, L1 PTE invalidation, clear-protection-fault-status, log-request, and 4K-page-only controls.
- `*_ACK` exposes per-VMID acknowledge bits.
- `*_ADDR_RANGE_LO32` and `*_ADDR_RANGE_HI32` define 32-bit low and 16-bit high portions for invalidate address range programming.

The context page-table address block repeats for contexts 0-15:

- `MMVM_CONTEXTn_PAGE_TABLE_BASE_ADDR_LO32` and `_HI32` provide physical page number low 32 bits and high 16 bits.
- `MMVM_CONTEXTn_PAGE_TABLE_START_ADDR_LO32` and `_HI32` provide logical page number low 32 bits and high 4 bits.
- `MMVM_CONTEXTn_PAGE_TABLE_END_ADDR_LO32` and `_HI32` provide logical page number low 32 bits and high 4 bits.

The per-PF/VF PTE fragment-size block defines a global `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` register and per-context variants for contexts 0-15. Each has `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT` fields.

The performance-counter control blocks define selection ranges and modes:

- `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` for each counter config register.
- Result-control fields `PERF_COUNTER_SELECT`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- Result readback fields split into `COUNTER_LO`, `COUNTER_HI`, and `COMPARE_VALUE`.

The shared-memory/aperture block defines:

- VF framebuffer size/offset pairs for VF0-VF15.
- PF framebuffer offset, default system-aperture physical address low/high parts, steering, local/cacheable DRAM address ranges, local sysmem address ranges, local FB address ranges, and local FB lock.
- `MMMC_VM_APT_CNTL` fields for forced uncached MTYPE, direct system access, fragment aperture interaction mode, local checks, 2M fragment capping, and local sysmem aperture control.
- `MMMC_VM_FB_NOALLOC_CNTL` fields for local/remote FB no-PTE allocation and router no-allocation modes.
- Harvest bypass and group return fault status bitmaps.
- VC framebuffer location, AGP bounds/base, and system aperture low/high logical address bounds.

## Control Flow

There is no executable control flow in this chunk. Control-flow impact is indirect: driver code includes this header and chooses register values by OR-ing shifted field values with these masks, or by applying masks to read-modify-write hardware registers. The repeated register-family layout implies external loops or helper macros may iterate over contexts, invalidate engines, VFs, or performance counters using corresponding address constants from other generated headers.

## State Model

The chunk models hardware register state as 32-bit bitfields. State is not stored in this header; the constants describe how callers address these hardware fields. Notable state domains visible here are:

- MMVM L2 cache, parity, bank-selection, fragment-size, and clock-gating state.
- Translation-assist request/response state.
- VM context enablement, page-table geometry, retry policy, and protection-fault interrupt/default behavior.
- TLB/page-table invalidation request, acknowledgment, semaphore, and address-range state across 18 invalidate engines.
- Performance-counter configuration and readback state.
- SR-IOV-style VF framebuffer size/offset state for VF0-VF15.
- PF/shared aperture, framebuffer, AGP, sysmem, no-allocate, steering, and fault bitmap state.

## Dependencies

This header depends on C preprocessor inclusion only. The constants are expected to be paired with address/register-offset definitions from sibling generated MMHUB 3.0.2 headers, especially files with matching register names in the same `asic_reg/mmhub` include directory. Runtime users are likely AMDGPU MMHUB, VM, GART, SR-IOV, fault, invalidation, clock-gating, and performance-monitoring code that uses common AMD register helper macros to set fields from `*_SHIFT`/`*_MASK`.

The constants also depend on the hardware specification remaining synchronized with the generated values. Field names, bit positions, and masks are the ABI between kernel code and MMHUB 3.0.2 silicon.

## Risks

- A wrong mask or shift can silently program the wrong hardware bit, causing VM faults, stale TLB entries, broken invalidation acknowledgment, incorrect page-table bounds, unusable performance counters, or invalid framebuffer/aperture layout.
- The chunk contains many copy-patterned register families. Manual edits are risky because context numbers, invalidate engine numbers, and VF numbers are easy to desynchronize while still compiling.
- Boundary incompleteness matters for reviewers: `MMVM_L2_CNTL4` begins before this chunk, and `MMMC_VM_MX_L1_TLB_CNTL` continues after this chunk. Any analysis of those two registers needs adjacent chunks.
- The `L` suffix makes these constants C long literals. On normal kernel targets this is expected, but consumers should still use the established AMD register helper macros/types to avoid sign-extension or width mistakes around high-bit masks such as `0x80000000L`.
- Because this is generated hardware-definition code, semantic validation cannot be done by unit tests alone. Correctness depends on comparison against the source hardware register database and on integration tests that exercise MMHUB VM programming paths.

## Unresolved Cross-Chunk References

- Earlier chunk: complete field list and comment header for `MMVM_L2_CNTL4`, including fields before `BPM_CGCGLS_OVERRIDE`.
- Earlier chunk: surrounding include guards, license/header provenance, and any generator metadata for the full `mmhub_3_0_2_sh_mask.h` file.
- Earlier or sibling files: register offset/address definitions for every register named here; this chunk only supplies field masks and shifts.
- Later chunk: remaining `MMMC_VM_MX_L1_TLB_CNTL` masks after `ENABLE_ADVANCED_DRIVER_MODEL_MASK`, likely including masks for `ECO_BITS`, `MTYPE`, and any further fields.
- Later chunks: continuation of `mmhub_mmutcl2_mmvmsharedvcdec` and any subsequent address blocks needed to understand the full shared VC register map.


### chunk_0efe4c6eb1ab_0004 lines 7202-7228

# Chunk Research: chunk_0efe4c6eb1ab_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 7202-7228

## Scope

This chunk is the final 27-line tail of the generated MMHUB 3.0.2 shift/mask header. It starts in the middle of the `MMMC_VM_MX_L1_TLB_CNTL` field definitions, covers the `mmhub_mmutcl2_mmvml2pspdec` address block, and closes the include guard with the file's final `#endif`.

The content is preprocessor-only register metadata. It defines no C functions, structs, enums, or runtime statements. The visible constants describe bit positions and bit masks for MMHUB L1 TLB control, VMID translation bypass/GPA mode, GPUVA VMID translation assist enablement, and default translation-fault physical-page attributes.

## APIs And Data Defined

- `MMMC_VM_MX_L1_TLB_CNTL__ECO_BITS_MASK` is `0x00000780L`, matching the `ECO_BITS` field that starts at bit 7 in the previous chunk.
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK` is `0x00003800L`, matching the `MTYPE` memory-type field that starts at bit 11 in the previous chunk.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS__SHIFT` and `_MASK` define a low 16-bit VMID bitmap at bits 0-15.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS__SHIFT` and `_MASK` define a high 16-bit VMID bitmap at bits 16-31.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE__SHIFT` and `_MASK` define a single enable bit at bit 0.
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB__SHIFT` and `_MASK` define a full 32-bit low address field.
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_PHYSICAL_PAGE_ADDRESS_MSB__SHIFT` and `_MASK` define a 4-bit high address field at bits 0-3.
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_IO`, `DEFAULT_SPA`, and `DEFAULT_SNOOP` shifts/masks define one-bit fault-default attributes at bits 4, 5, and 6.

The matching register offsets live in `mmhub_3_0_2_offset.h`: `regMMMC_VM_MX_L1_TLB_CNTL` at `0x0873`, `regMMUTCL2_TRANSLATION_BYPASS_BY_VMID` at `0x0a14`, `regMMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL` at `0x0a17`, `regMMUTC_TRANSLATION_FAULT_CNTL0` at `0x0a1a`, and `regMMUTC_TRANSLATION_FAULT_CNTL1` at `0x0a1b`, all with base index `0`.

## Control Flow

There is no direct control flow in this chunk. The macros influence driver behavior through token-pasting field helpers such as `REG_SET_FIELD`, paired with MMIO helpers such as `RREG32_SOC15` and `WREG32_SOC15`.

Visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` use the `MMMC_VM_MX_L1_TLB_CNTL` field macros during MMHUB setup and teardown:

- `mmhub_v3_0_2_init_tlb_regs()` reads `regMMMC_VM_MX_L1_TLB_CNTL`, enables the L1 TLB, sets system access mode, enables advanced driver model, clears unmapped system-aperture access, clears `ECO_BITS`, sets `MTYPE`, then writes the register back.
- The disable path reads the same register and clears `ENABLE_L1_TLB` and `ENABLE_ADVANCED_DRIVER_MODEL`.

No direct in-tree consumer was visible in this search for the `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`, or `MMUTC_TRANSLATION_FAULT_CNTL*` names, but they remain part of the generated register API and may be consumed by platform-specific code, future code, diagnostics, or out-of-tree users.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers of `MMMC_VM_MX_L1_TLB_CNTL` affect MMHUB address-translation state, including whether the L1 TLB is enabled, how system access is handled, whether the advanced driver model is active, and which memory type is programmed.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` fields describe per-VMID control bitmaps. If programmed by consumers, they can make selected VMIDs bypass translation or use GPA mode.
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE` describes a control bit for GPUVA/VMID translation assist state.
- `MMUTC_TRANSLATION_FAULT_CNTL0` and `MMUTC_TRANSLATION_FAULT_CNTL1` together describe the default physical page address and attributes used when translation fault handling falls back to a default mapping.
- The closing `#endif` terminates the header guard opened near the top of the file, so every macro in the full header depends on this line for normal guarded inclusion.

## Dependencies

- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h`, which provides register addresses for the shift/mask macros.
- Field-setting helpers depend on the exact naming convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes the MMHUB 3.0.2 register headers through the normal AMDGPU register stack and uses these names through SOC15 MMIO helpers.
- Related generated headers for MMHUB 3.0.0, 3.0.1, and 3.3.0 contain near-identical definitions for these fields, indicating this chunk is part of a repeated ASIC register-map contract rather than hand-authored logic.

## Risks And Invariants

- The masks and shifts must remain numerically consistent. A mismatch between a field's shift and mask would make `REG_SET_FIELD` style helpers clear or update the wrong bits.
- The `MMMC_VM_MX_L1_TLB_CNTL` definitions are split across chunks. This chunk contains only the trailing masks for `ECO_BITS` and `MTYPE`; any review of the full register requires the previous chunk's shifts and earlier masks.
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID` partitions all 32 bits into two 16-bit VMID bitmaps. Overlap or a width change would alter per-VMID translation behavior.
- `MMUTC_TRANSLATION_FAULT_CNTL1` uses bits 0-6 only. The high address field and attribute bits must not overlap because they jointly construct a default fault mapping.
- The constants use `L` suffixed 32-bit-style literals. Changing literal spelling or macro names can break generated-header compatibility and token-pasting users even if the intended values are unchanged.
- Removing or moving the final `#endif` would break the include guard for the entire `mmhub_3_0_2_sh_mask.h` header.

## Unresolved Cross-Chunk References

- The beginning of `MMMC_VM_MX_L1_TLB_CNTL`, including its register comment, field shifts, and earlier masks, is immediately before this requested line range.
- The include guard name and license/header prologue are outside this chunk near the top of the file.
- The actual MMIO register offsets are outside this file in `mmhub_3_0_2_offset.h`.
- The semantics of `GPA_MODE_VMIDS`, translation assist, and translation fault defaults cannot be fully confirmed from this header alone; authoritative behavior is in hardware documentation and any consuming driver code outside this chunk.
- Any generated-source database used to produce the MMHUB 3.0.2 register map is not visible here, so this chunk can verify local shape and consumers but not the upstream reason for each field.

