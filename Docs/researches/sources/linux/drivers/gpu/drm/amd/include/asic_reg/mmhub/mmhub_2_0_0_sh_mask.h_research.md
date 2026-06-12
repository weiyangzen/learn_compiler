# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5b684fb5cf93_0001: lines 1-2454
- chunk_594088a15a06_0002: lines 2455-4838
- chunk_be835e4749dc_0003: lines 4839-7300
- chunk_d5a92e0dec45_0004: lines 7301-7567

## Synthesized Findings

### chunk_5b684fb5cf93_0001 lines 1-2454

# Chunk Research: chunk_5b684fb5cf93_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`  
Line range: 1-2454

## Scope

This chunk is the first segment of a generated AMD MMHUB 2.0.0 register shift/mask header. It opens the license and include guard, then defines bitfield shift and mask constants for the start of the MMHUB register map. There are no C functions, types, variables, or executable statements in this chunk; its API surface is entirely C preprocessor definitions consumed by register access code elsewhere in the AMDGPU/DC driver.

The chunk contains about 2,163 `#define` entries: the include guard, roughly 2,002 `DAGB0_*` field macros, and the first 160 `MMEA0_*` field macros.

## APIs And Exports

The exported convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: unshifted 32-bit mask for that field, usually with an `L` suffix.

The header must be used with sibling generated headers:

- `mmhub_2_0_0_offset.h` supplies register addresses such as `mmDAGB0_RDCLI0`, `mmDAGB0_CNTL_MISC2`, and `mmMMEA0_DRAM_RD_CLI2GRP_MAP0`.
- `mmhub_2_0_0_default.h` supplies reset/default values such as `mmDAGB0_RDCLI0_DEFAULT` and `mmMMEA0_DRAM_RD_CLI2GRP_MAP0_DEFAULT`.
- Consumers then combine offsets, masks, and shifts with SOC15 register helpers such as `RREG32_SOC15` and `WREG32_SOC15`.

Major exported blocks in this line range:

- Include guard `_mmhub_2_0_0_SH_MASK_HEADER`.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI18`: repeated read-client controls with virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD fields.
- `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, and `DAGB0_RD_ADDR_DAGB`: read-side global control fields for clock/windowing, GMI credit/level/burst/lazy timer, and DAGB enable/jump/self-init/identity fields.
- `DAGB0_RD_OUTPUT_DAGB_*`, `DAGB0_RD_ADDR_DAGB_*`, and `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`: per-VC read burst, lazy timer, priority, bandwidth, and OSD definitions.
- `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, and several `DAGB0_RDCLI_*_PENDING` full-width busy indicators.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI18`: write-client controls mirroring the read-client layout.
- `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`, write-side burst/lazy/VC controls, TLB/data/misc credit fields, pending/busy indicators, and GPU snoop override fields.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: delay, virtual-channel remap, bandwidth timing, and clock-gating-disable bitfields. `DAGB0_CNTL_MISC2__DISABLE_*_CG_MASK` fields are directly used by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c` when enabling/disabling and querying MMHUB clock gating.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: full-width status masks.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`: performance counter result/configuration fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE131`: full-width reserved register masks.
- Start of address block `mmhub_mmea_mmeadec`, including `MMEA0_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA0_DRAM_WR_CLI2GRP_MAP0/1`, `MMEA0_DRAM_RD_GRP2VC_MAP`, `MMEA0_DRAM_WR_GRP2VC_MAP`, `MMEA0_DRAM_RD_LAZY`, and the first two shift macros for `MMEA0_DRAM_WR_LAZY`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to compile-time preprocessing and to downstream register-access code. The only structural control is the include guard opened on lines 21-22. The closing `#endif` is outside this chunk.

The practical downstream flow is:

1. Driver code includes the offset, shift/mask, and default headers for MMHUB 2.0.0.
2. Code reads or writes a register address from the offset header.
3. Field masks from this header are used to clear, test, or set specific bits.
4. Field shifts from this header are used when packing or unpacking multi-bit field values.

Visible example from the repository: `amdgpu/mmhub_v2_0.c` includes this header and uses `DAGB0_CNTL_MISC2__DISABLE_WRREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_WRRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_TLBWR_CG_MASK`, and `DAGB0_CNTL_MISC2__DISABLE_TLBRD_CG_MASK` to update and inspect MMHUB medium-grain clock gating.

## State Model

This chunk does not own mutable software state. It describes hardware state layout:

- DAGB read/write client configuration registers encode arbitration, urgency, bandwidth, TLB-credit, OSD, VC, burst, lazy timer, and pending/busy state.
- DAGB clock-gating and misc registers encode hardware clock-gating-disable bits and VC remapping/timing knobs.
- Performance counter fields encode selected counter source/range, mode, enable, clear, result width, and counter address.
- MMEA DRAM client-to-group, group-to-VC, and lazy-timing fields encode DRAM traffic grouping and request accumulation parameters.

The repeated client and VC definitions are highly regular. Most `RDCLI*` and `WRCLI*` registers share identical field positions and masks, which makes them suitable for table-driven or generated code but also means a single generator bug would replicate across many client definitions.

## Dependencies

Direct dependencies are minimal because this header includes no other file. Its correctness depends on external generated register metadata:

- The register names must match address definitions in `mmhub_2_0_0_offset.h`.
- The field layouts must match reset/default constants in `mmhub_2_0_0_default.h`.
- The macro names must match the SOC/IP version selected by AMDGPU and DC source files.
- Consumers rely on Linux/AMDGPU register helpers and field-manipulation idioms, not on helper functions in this header.

Known direct include sites from this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`

Sibling generated `mmhub_*_sh_mask.h` files define many same-named register-field macros for other IP versions. This makes include ordering and ASIC-specific source-file boundaries important: two MMHUB shift/mask headers with overlapping macro names should not be included into the same C translation unit unless their values are intentionally identical and guarded against redefinition problems.

## Risks

- Register programming risk: incorrect masks or shifts can silently write the wrong hardware bits, causing GPU memory hub faults, broken clock gating, invalid arbitration, performance counter errors, or hangs.
- Cross-header skew risk: offset/default headers and this shift/mask header are generated separately. If one is updated without the others, field names may still compile but target incorrect registers or values.
- Macro namespace risk: names such as `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK` are global preprocessor symbols. Other MMHUB IP-version headers contain same or similar macro names, so accidental mixed-version inclusion can produce macro redefinition warnings or incorrect constants.
- Reserved-register risk: `DAGB0_RESERVE*` entries expose full-width masks for reserved addresses. Downstream code should not treat their presence as permission to program reserved registers.
- Chunk-boundary risk: this line range ends in the middle of the `MMEA0_DRAM_WR_LAZY` register definition, so this chunk alone is not a complete description of that register.
- Generated-file maintenance risk: manual edits are fragile because the file is a generated hardware contract. Any correction should ideally come from the register database/generator rather than ad hoc source edits.

## Unresolved Cross-Chunk References

- The include guard opened in this chunk is not closed here; the closing `#endif` appears in a later chunk.
- `MMEA0_DRAM_WR_LAZY` starts at lines 2452-2454, but most of its shifts and all of its masks continue after this chunk.
- The remainder of `mmhub_mmea_mmeadec` continues after this chunk, including CAM controls, priority/page/return-bus fields, and additional MMEA/MHUB register families that are needed for a full-file MMHUB field summary.
- Later chunks are needed to identify all MMHUB 2.0.0 field families, verify whether more fields are directly consumed by driver code, and synthesize the final per-file report.


### chunk_594088a15a06_0002 lines 2455-4838

# Chunk Research: chunk_594088a15a06_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`
Line range: 2455-4838

## Scope

This chunk is a generated AMDGPU MMHUB 2.0.0 register shift/mask header segment. It contains only preprocessor `#define` constants and comment delimiters; it defines no C functions, structs, enums, storage, or executable control flow. The macros are the local API surface used by register access code to compose, extract, and document bitfields for MMHUB memory arbitration, address decode, power control, performance counters, L1 TLB status, and the start of ATC L2 control.

The range starts in the middle of `MMEA0_DRAM_WR_LAZY` and ends in the middle of `MM_ATC_L2_CNTL2`, so both boundary registers require adjacent chunks for complete per-register coverage.

## API Surface

The public API in this chunk is a set of shift and mask macros named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Each pair identifies a field's bit offset and masked bit range in a 32-bit hardware register value. Mask constants use an `L` suffix and are intended for C preprocessor use with AMD register helper macros and read-modify-write paths elsewhere in the DRM AMDGPU driver.

Major register families covered:

- `MMEA0_DRAM_*`: DRAM request accumulation, CAM depth/reorder controls, page burst limits, and read/write priority policies based on age, queuing, fixed priority, urgency, and quantum thresholds.
- `MMEA0_ADDRNORM*`, `MMEA0_ADDRDEC*`, and `MMEA0_ADDRDECDRAM*`: address normalization, DRAM hole and NP2 channel configuration, bank/hash/channel-select controls, harvest address windows, base/mask/config/selection fields for chip-select groups, and redundant memory selection fields.
- `MMEA0_IO_*`: I/O read/write client-to-group mapping, combine flush controls, group burst limits, priority aging/queuing/fixed/urgency/quantum fields, and large urgency-masking matrices.
- `MMEA0_SDP_*`: SDP arbitration, DRAM and I/O priority, credits, tag and virtual-channel reserve pools, virtual-channel data reserve pools, and request control overrides.
- `MMEA0_MISC*`, `MMEA0_LATENCY_SAMPLING`, `MMEA0_CGTT_CLK_CTRL`: miscellaneous arbitration behavior, early write return controls, link manager timing, chip-select switching behavior, latency sampler selectors, and clock/power gating timing and overrides.
- `MMEA0_PERFCOUNTER*`, `MMEA0_EDC_*`, `MMEA0_ERR_STATUS`, `MMEA0_DSM_*`: performance counter low/high/config/result controls, EDC count/mode/status fields, error status bits, and diagnostic/error-injection controls for multiple command/data/page memories.
- `PCTL_*`: power-controller miscellaneous controls, deep-sleep masks/overrides, power-gating ignore and DAGB settings, RENG RAM index/data/execute controls for PCTL instances 0-2, state-controller save/exclusion ranges, per-instance misc controls, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status bits for TLB0-TLB7 and L1 performance counter config/result/low/high fields.
- `MM_ATC_L2_CNTL`: ATC L2 translation request and cache invalidation controls.
- Start of `MM_ATC_L2_CNTL2`: the first four shift definitions for ATC L2 bank/cache update behavior.

## Control Flow

There is no runtime control flow in this chunk. The logical flow is declarative and register-ordered:

1. The chunk continues the `MMEA0_DRAM_WR_LAZY` register from the previous chunk.
2. It proceeds through the remainder of the `MMEA0` memory engine/arbitration/address-decode block.
3. It transitions at line 4298 into `addressBlock: mmhub_pctldec`, defining PCTL power/deep-sleep/register-engine/perf-counter bitfields.
4. It transitions at line 4706 into `addressBlock: mmhub_l1tlb_mmvml1pfdec`, defining repeated TLB status fields.
5. It transitions at line 4749 into `addressBlock: mmhub_l1tlb_mmvml1pldec`, defining L1 perf-counter configuration and result control.
6. It transitions at line 4809 into `addressBlock: mmhub_l1tlb_mmvml1prdec`, defining L1 perf-counter low/high result fields.
7. It transitions at line 4820 into `addressBlock: mmhub_mmutcl2_mmatcl2dec`, defining ATC L2 control fields until the chunk boundary cuts off `MM_ATC_L2_CNTL2`.

Consumers provide the executable behavior by including this header and applying these masks/shifts to MMIO register reads and writes.

## State Model

The file itself has no mutable software state. The macros describe mutable hardware register state in MMHUB blocks:

- Arbitration and priority state for DRAM, GMI, I/O, and SDP traffic.
- Address decode state for normalized address ranges, DRAM holes, NP2 channel mapping, chip-select base/mask/config, row/column selection, and harvest windows.
- Power-management state for deep sleep, power gating, register save ranges, RENG execution, and clock gating overrides.
- Observability state for performance counters, latency sampling, TLB busy/parity status, EDC counters, and error status.
- Diagnostic state for DSM irritator values, single-write controls, and error injection delays.

Because fields are represented independently as macros, correctness depends on external code pairing the right register address macro with the matching shift/mask macro from this header.

## Dependencies

Direct dependencies visible in this chunk are minimal:

- The header guard and copyright/license are outside this line range but govern the file as a whole.
- The macros depend on register address definitions from companion MMHUB headers, typically the corresponding `*_offset.h` file or related generated register headers.
- Consumers depend on AMDGPU register helper conventions such as shifting values into `*_MASK` ranges and extracting values by applying `*_MASK` then shifting by `*_SHIFT`.
- Similar macro names appear across other MMHUB generations, so version-specific users must include the matching `mmhub_2_0_0_sh_mask.h` rather than assuming compatible bit layouts across IP versions.

No local include directives or type dependencies are introduced within this chunk.

## Risks

- Boundary risk: line 2455 omits the first two shift definitions and the register comment for `MMEA0_DRAM_WR_LAZY`; line 4838 omits the remaining `MM_ATC_L2_CNTL2` shifts and all masks. A merged report must reconcile these partial registers with neighboring chunks.
- Silent hardware misprogramming risk: a wrong shift/mask value compiles cleanly but can write or read the wrong hardware bits.
- Cross-generation risk: many names are reused in other MMHUB headers while bit positions can differ, especially ATC L2 fields in later versions. Consumers must not mix masks from this file with offsets from another IP generation.
- Read-modify-write risk: fields sharing a register require callers to preserve unrelated bits with the correct mask discipline.
- Signedness/width risk: masks such as `0x80000000L`, `0xFFFFFFFFL`, and high-half masks rely on callers using suitable unsigned-width operations when composing 32-bit register values.
- Repetition risk: repeated register families for read/write, channel 0/1, chip-select groups, PCTL instances, and perf counters make copy/paste mistakes hard to detect by compiler diagnostics.

## Unresolved Cross-Chunk References

- Previous chunk: complete `MMEA0_DRAM_WR_LAZY` context starts before line 2455, including the `GROUP0_DELAY` and `GROUP1_DELAY` shifts and the register comment.
- Next chunk: complete `MM_ATC_L2_CNTL2` context continues after line 4838, including additional fields such as VMID/update wildcard behavior and the associated masks.
- Companion address definitions: this chunk defines bitfields only; the actual register offsets for all `MMEA0_*`, `PCTL_*`, `MMMC_VM_MX_L1_*`, and `MM_ATC_L2_*` registers must be resolved from the matching generated offset/header file.
- Semantic values for enumerated-looking fields such as priority modes, cache invalidate modes, perf counter select/mode values, and DSM injection modes are not defined in this chunk.


### chunk_be835e4749dc_0003 lines 4839-7300

# Chunk Research: chunk_be835e4749dc_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`
Line range: 4839-7300

## Scope

This chunk is a generated-style slice of the AMD MMHUB 2.0.0 shift/mask header. It contains preprocessor constants for hardware register bitfields, not executable driver logic. The exported API is a set of `#define` macros ending in `__SHIFT` or `_MASK`, grouped by register-name comments and address-block comments.

The range contains 2,124 `#define` lines: 1,060 shift macros and 1,064 mask macros across 324 visible register names. It starts in the tail of the `MM_ATC_L2_CNTL2` bitfield definitions and ends at `MMVM_PCIE_ATS_CNTL_VF_1`, before the remaining VF ATS control registers.

## APIs And Data Defined

The visible interface is the macro naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these macros with matching MMHUB register offsets and AMDGPU register read/write helpers to pack, update, or extract individual fields.

Major register families in this chunk:

- Tail of `mmhub_mmutcl2_mmatcl2dec`: ATC L2 cache data, status, parity/error status, clock/power controls, and SDP port clock-enable fields.
- `mmhub_mmutcl2_mmvml2pfdec`: MMVM L2 cache controls, invalidation policy, status, dummy page fault address/control, protection fault control/status/address/default-address fields, context1 identity aperture/physical offset fields, L2 cache partitioning, real-time class grouping, reserved-client bank selection, cache parity controls, IH logging, clock gating, GCR, and walker throttle registers.
- `mmhub_mmutcl2_mmvml2vcdec`: 16 VM context control registers, a context-disable bitmap, invalidation engine semaphore/request/ack registers for engines 0-17, invalidation address ranges, and page table base/start/end registers for contexts 0-15.
- `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec`: eight L2 performance counter configuration registers, result control, and counter low/high result fields.
- `mmhub_mmutcl2_mmvmsharedhvdec`: VF framebuffer size/offset windows for VFs 0-31, MARC enable/base/relocation/length fields for four windows, IOMMU enable/performance bits, and the start of PCIe ATS control fields for PF and VFs.

## Control Flow

There is no runtime control flow in this range. There are no functions, branches, loops, conditionals, structs, enums, or storage definitions. The ordering is the generated register-map order:

1. Complete the ATC L2 cache/status/power/SDP bitfield block that began before this chunk.
2. Define L2 VM cache, fault, identity aperture, logging, parity, clock, and walker-throttle fields.
3. Define per-context translation controls, invalidation engines, invalidation address ranges, and page-table address fields.
4. Define L2 performance counter programming and result fields.
5. Define shared hypervisor-facing VF aperture, MARC remap, IOMMU, and ATS fields, ending mid-ATS VF sequence.

Hardware sequencing such as enabling contexts, invalidating TLBs, polling acknowledgements, clearing fault status, or reading performance counters is supplied by driver code outside this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate kernel objects, or take locks.

The constants indirectly describe mutable MMHUB hardware state. When used by register access code, these fields control or observe:

- ATC L2 cache entries, cached virtual/physical page data, parity/error reporting, clock gating, memory light sleep, and SDP port handshakes.
- MMVM L2 cache enablement, queue sizing, PDE/PTE cache modes, cache invalidation, forced cache misses, bank selection, fragment sizes, parity injection/checking, and busy/error status.
- Fault handling policy for range, PDE, translation, NACK, dummy-page, valid/read/write/execute faults, retry/no-retry interrupts, crash-on-fault behavior, fault status decoding, and captured fault addresses.
- Context-level VM translation setup: enable bits, page-table depth/block size, retry behavior, per-fault interrupt/default handling, context disable bits, page table base, and logical start/end apertures.
- Invalidation engines: ownership semaphore bits, per-VMID invalidation request masks, flush type, L2 PTE/PDE and L1 PTE invalidation selectors, protection-fault status clearing, logging requests, 4K-only invalidation, acknowledgement masks, and logical address ranges.
- Performance counter selection, range/end selection, mode, enable/clear, result select, start/stop triggers, stop-on-saturate, and low/high counter result state.
- SR-IOV and hypervisor-visible memory translation state, including per-VF framebuffer size/offset, MARC base/relocation/length/read-only/enable controls, global IOMMU enable, performance optimization, PCIe ATS STU, and ATC enable bits.

## Dependencies

Visible and inferred dependencies:

- The companion offset header for MMHUB 2.0.0 is expected to define matching register address macros for these register names, most likely under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/`.
- AMDGPU MMHUB/GMC/VM code includes this generated header and uses these `__SHIFT` and `_MASK` macros with register access helpers for bit packing and read-modify-write operations.
- The full file's include guard, license, and earlier address-block context are outside this chunk.
- The authoritative source for the bit positions is AMD's generated register database or hardware specification; this chunk alone cannot prove masks match silicon behavior.
- The macros live in the C preprocessor global namespace after inclusion, so consumers must include the MMHUB 2.0.0 header that matches the target ASIC generation.

## Risks And Invariants

- Boundary risk: line 4839 starts after the `MM_ATC_L2_CNTL2` register comment and after several shift fields for that register; only the final `L2_CACHE_VMID_MODE` and `L2_CACHE_UPDATE_WILDCARD_REFERENCE_VALUE` shifts plus masks are visible in this chunk.
- Boundary risk: line 7300 ends at `MMVM_PCIE_ATS_CNTL_VF_1`; the VF ATS sequence continues after this chunk, so VFs 2 and later are unresolved here.
- For every complete field, the mask must match the shift and field width. Mismatches silently corrupt register packing/extraction.
- Many fields are control bits with hardware side effects: invalidation request bits, fault-status clear bits, parity force bits, cache force-miss bits, counter clear bits, and crash-on-fault bits are not ordinary passive state.
- Per-engine invalidation macros are highly repetitive for engines 0-17. Copy/paste or generation errors are hard to spot because the field layout is intentionally identical across engines.
- Context control macros are repeated for contexts 0-15; using a macro from the wrong context can program the wrong VMID/context aperture while appearing type-correct to the preprocessor.
- Fault control fields distinguish retry, no-retry, default-page, interrupt, status-clear, and crash behavior. Consumers must preserve unrelated bits and follow hardware sequencing when clearing or allowing fault-address updates.
- Page table base fields are full 64-bit values split into LO32/HI32 registers, while context start/end and some fault/default/MARC fields expose only high 4 or high 20 bits in the high register. Consumers must use the matching address width and alignment rules.
- VF framebuffer and MARC registers affect SR-IOV or hypervisor-visible address translation. Incorrect masks could map a VF to the wrong framebuffer aperture or relocation window.
- The generated header does not encode access type, write-one-to-clear semantics, reset values, ordering requirements, or required polling delays.

## Unresolved Cross-Chunk References

- The beginning of the file, include guard, license, earlier address blocks, and most of the `mmhub_mmutcl2_mmatcl2dec` ATC L2 block precede line 4839.
- The `MM_ATC_L2_CNTL2` register comment and its first four shift fields are immediately before this chunk.
- The rest of the PCIe ATS VF register sequence, starting with `MMVM_PCIE_ATS_CNTL_VF_2`, continues after line 7300.
- Matching offset macros, register base indices, and access helpers are outside this shift/mask chunk.
- Driver code that sequences MMHUB initialization, VM context setup, TLB invalidation, fault handling, SR-IOV aperture programming, MARC setup, and performance counter reads is outside this header and must be consulted to determine runtime behavior.


### chunk_d5a92e0dec45_0004 lines 7301-7567

# Chunk Research: chunk_d5a92e0dec45_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`  
Line range: 7301-7567

## Scope

This chunk is the terminal portion of an AMDGPU MMHUB 2.0.0 register shift/mask header. It exports C preprocessor constants for register bitfield shifts and masks, grouped by hardware address block comments. There are no functions, structs, runtime branches, or inline helpers in this range; the public surface is the set of `#define` names consumed by other driver code when composing or decoding MMHUB register values.

## APIs And Exports

The chunk defines bitfield metadata for several MMHUB/MMUTCL2 register groups:

- `MMVM_PCIE_ATS_CNTL_VF_2` through `MMVM_PCIE_ATS_CNTL_VF_31`: each virtual-function ATS control register exposes `ATC_ENABLE` at bit 31 with mask `0x80000000L`.
- `MMUTCL2_CGTT_CLK_CTRL`: clock-gating/timing fields for `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_OVERRIDE_EXTRA`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE`, and `SOFT_OVERRIDE`.
- `MMMC_SHARED_ACTIVE_FCN_ID`: active function identity fields, including low-bit `VFID` and high-bit `VF`.
- `mmhub_mmutcl2_mmvmsharedpfdec` block fields: northbridge MMIO base/limit/control/arbitration, top-of-DRAM values, framebuffer offset, default system aperture physical page number, steering, virtualization reset requests, memory power timing, cacheable DRAM window, APT controls, and local HBM address window/lock fields.
- `mmhub_mmutcl2_mmvmsharedvcdec` block fields: framebuffer and AGP location windows, system aperture logical low/high bounds, and `MMMC_VM_MX_L1_TLB_CNTL` L1 TLB control flags/modes.
- `mmhub_mmutcl2_mmatcl2pfcntrdec` block fields: ATC L2 performance counter low/high result registers, including high-half counter and compare value.
- `mmhub_mmutcl2_mmatcl2pfcntldec` block fields: ATC L2 performance counter configuration for counters 0 and 1 plus result control triggers, selection, clear, enable-any, and stop-on-saturate bits.

The final line closes the header guard with `#endif`, so this chunk also marks the end of the header.

## Control Flow

There is no executable control flow. The only compile-time structure is comments grouping register definitions by address block and the closing preprocessor `#endif`. Downstream control flow is external: driver code will include this header and use the macros with register read/modify/write helpers, usually by shifting field values and applying masks.

## State And Data Model

The state represented here is hardware register layout, not in-memory driver state. Each register field is modeled as a pair of constants:

- `...__SHIFT` gives the least-significant bit position of the field.
- `..._MASK` gives the field mask in a 32-bit register value.

Notable modeled hardware state includes PCIe ATS enablement per VF, MMUTCL2 clock-gating overrides, active PF/VF identity, MMIO aperture settings, DRAM/framebuffer/system aperture address windows, virtualization reset request bits, HBM/cacheable DRAM ranges, L1 TLB behavior, and ATC L2 performance counter setup/results.

## Dependencies

This chunk depends on C preprocessor inclusion semantics and on naming conventions established elsewhere in the same generated AMD register headers. The macros here are useful only with corresponding register address definitions, register access helpers, and field assembly patterns outside this chunk. The address block comments imply alignment with MMHUB 2.0.0 hardware documentation and with companion files that define register offsets and possibly default values.

No local includes or external symbols are referenced directly inside the chunk. Consumers are expected to know which `mmMM...` register address macro pairs with each shift/mask macro.

## Risks

The largest risk is silent hardware programming error if any shift or mask is wrong, because these macros are compile-time constants with no validation in this header. Repeated VF definitions are mechanically uniform, which reduces complexity but makes copy/paste or generator mistakes hard to notice in review. Fields using high bits, such as `ATC_ENABLE`, `VF`, `PF`, and performance counter control bits, require callers to preserve unrelated bits during read/modify/write operations.

Several address fields use partial masks such as `0x00FFFFFFL`, `0x000FFFFFL`, `0x3FFFFFFFL`, or split LSB/MSB page-number registers. Callers must apply the same address granularity and split/register pairing expected by the hardware; this chunk does not document units or alignment. Performance counter control fields expose clear/enable/trigger bits, so misuse by consumers could reset counters or change measurement windows unexpectedly.

## Unresolved Cross-Chunk References

- The chunk begins at `MMVM_PCIE_ATS_CNTL_VF_2`; definitions for VF 0 or VF 1, and the register address macros for all VF ATS control registers, are outside this range.
- The header guard name and opening `#ifndef`/`#define` are outside this range; only the terminating `#endif` is visible.
- Companion offset/address definitions for these shift/mask macros are outside this chunk and are required to identify the actual MMIO register addresses.
- Any driver code that programs MMHUB apertures, ATS, TLB controls, virtual reset requests, or ATC performance counters is outside this chunk, so runtime sequencing and locking requirements cannot be verified here.

