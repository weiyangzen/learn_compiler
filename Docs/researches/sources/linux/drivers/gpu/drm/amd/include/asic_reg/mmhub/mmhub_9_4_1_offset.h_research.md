# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a5f63372b17_0001: lines 1-2478
- chunk_20a77d2862aa_0002: lines 2479-4978
- chunk_7b26f36efb05_0003: lines 4979-7454
- chunk_8caeb93f9f36_0004: lines 7455-7789

## Synthesized Findings

### chunk_6a5f63372b17_0001 lines 1-2478

# Chunk Research: chunk_6a5f63372b17_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 1-2478

## Scope

This chunk is the opening slice of the generated AMDGPU MMHUB 9.4.1 register-offset header. It contains copyright/license text, the start of the include guard `_mmhub_9_4_1_OFFSET_HEADER`, and C preprocessor register-address macros only. No functions, structs, enums, inline helpers, executable statements, or runtime branches are defined in this range.

Each visible register normally appears as a pair:

- `mm...` gives the register offset token used by SOC15 register helpers.
- `mm..._BASE_IDX` gives the register-base index, consistently `1` for the visible MMHUB 9.4.1 macros in this chunk.

The chunk covers complete DAGB decoder address blocks `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec4`, complete EA/MMEA decoder blocks `mmhub_ea_mmeadec0` and `mmhub_ea_mmeadec1`, and the leading partial part of `mmhub_ea_mmeadec2`. The requested range ends at line 2478 on the offset macro `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; its matching `_BASE_IDX` line and the rest of MMEA2 are outside this chunk.

## APIs And Data Defined

The exported API is a large set of preprocessor constants consumed by AMDGPU MMIO access macros such as `SOC15_REG_ENTRY`, `RREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.

Visible address blocks:

- Lines 26-1303: `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec4`, with hardware base addresses `0x68000`, `0x68200`, `0x68400`, `0x68600`, and `0x68800`. The generated offsets run from `mmDAGB0_RDCLI0` at `0x0000` through `mmDAGB4_RESERVE13` at `0x027f`.
- Lines 1306-1773: `mmhub_ea_mmeadec0`, base address `0x68a00`, with offsets from `mmMMEA0_DRAM_RD_CLI2GRP_MAP0` at `0x0280` through `mmMMEA0_EDC_CNT3` at `0x0394`.
- Lines 1776-2243: `mmhub_ea_mmeadec1`, base address `0x68f00`, with offsets from `mmMMEA1_DRAM_RD_CLI2GRP_MAP0` at `0x03c0` through `mmMMEA1_EDC_CNT3` at `0x04d4`.
- Lines 2246-2478: the first part of `mmhub_ea_mmeadec2`, base address `0x69400`, from `mmMMEA2_DRAM_RD_CLI2GRP_MAP0` at `0x0500` through `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01` at `0x0573`.

The DAGB blocks define per-decoder read/write client and arbitration-control offsets. Each instance has the same register pattern: `RDCLI0`-`RDCLI15`, read control/GMI/address/output/lazy-timer/clock-control registers, read VC controls, read pending/status/credit registers, `WRCLI0`-`WRCLI15`, write control/GMI/address/data/output/lazy-timer/clock-control registers, write VC controls, write pending/status/credit registers, GPU snoop override registers, FIFO/full/credit status registers, performance counter low/high/config/result control registers, and reserved slots.

The MMEA blocks define external-address/effective-address decoder offsets. MMEA0 and MMEA1 are complete in this range and include DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy and CAM controls, page/group burst controls, priority age/queuing/fixed/urgency/quantum registers, address normalization ranges, DRAM/GMI hole and non-power-of-two channel controls, bank/misc decode configuration, DRAM/GMI hash and harvest controls, replicated `ADDRDEC0`-`ADDRDEC2` chip-select decode tables, SDP arbitration/priority/credits/reserve/request controls, misc/latency/performance counter registers, EDC counters, DSM controls, clock control, error status, and address-decode select registers.

MMEA2 begins with the same generated layout as MMEA0/MMEA1 but is incomplete in this chunk. The visible MMEA2 portion includes DRAM/GMI mapping and priority registers, address-normalization and address-hash controls, and the beginning of `ADDRDEC0` through `COL_SEL_HI_CS01`.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow indirectly when driver code token-pastes or passes them to MMIO helper macros.

Typical consuming flow:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_offset.h` together with the matching `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h`.
2. Code passes an `mm...` offset macro to SOC15 register helpers, sometimes with an additional per-instance offset.
3. Matching field masks from `mmhub_9_4_1_sh_mask.h` are used with helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `SOC15_REG_FIELD`.

Visible examples from the consumer include DAGB stride calculations such as `mmDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - mmDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `mmDAGB1_CNTL_MISC2 - mmDAGB0_CNTL_MISC2`, plus RAS/EDC tables that reference `mmMMEA0_EDC_CNT`, `mmMMEA1_EDC_CNT`, `mmMMEA2_EDC_CNT`, and sibling EDC/error-status registers.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or write:

- DAGB register offsets describe read/write client routing, outstanding-request status, VC controls, TLB/data/misc credits, FIFO fullness/emptiness, GPU snoop override behavior, clock gating controls, delay/misc controls, and local performance counters.
- MMEA register offsets describe DRAM/GMI/IO request grouping, virtual channel mapping, priority and arbitration policy, address normalization, address decode/hash/chip-select mapping, SDP arbitration, latency sampling, EDC/DSM/error state, and performance counters.
- `_BASE_IDX` values select the SOC15 register base table entry. In this chunk they are all `1`; changing these values would redirect otherwise-correct register offsets to a different base mapping.

Incorrect macro data would not corrupt local memory in this header, but would cause consumers to access the wrong MMIO register or wrong instance. That can misprogram memory routing, address decode, snoop overrides, error handling, or performance/RAS accounting.

## Dependencies

- Direct C consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this offset header on line 27.
- Matching generated metadata headers: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h` supplies field shifts/masks, and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values.
- Register access depends on SOC15 AMDGPU helpers from the surrounding driver stack (`soc15.h`, `soc15_common.h`, and AMDGPU register accessor macros). Those helpers expect exact `mm...` names and `_BASE_IDX` companions.
- Similar MMHUB generation headers exist for other ASIC versions, but the numeric offsets and base-index values here are ASIC-specific contract data and should not be inferred from older `mmhub_1_0`, `mmhub_2_0_0`, or `mmhub_9_3_0` files.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-word offset error can silently redirect MMIO reads/writes to a different MMHUB register.
- Macro spelling is part of the API. Generated tables, token-pasting helpers, and driver references depend on exact names such as `mmDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `mmMMEA0_EDC_CNT`.
- Repeated instance blocks must stay aligned. DAGB0-4 use a regular `0x80` register-offset stride, and MMEA0-2 use a regular `0x140` offset stride; driver code and human review may depend on those relationships.
- The visible `_BASE_IDX` values are uniformly `1`; replacing them with values copied from older ASIC headers where base index `0` appears would be a hardware-addressing bug.
- Some gaps are intentional generated register-space holes, especially inside MMEA blocks before IO registers, EDC/DSM controls, and later status registers. These gaps should not be compacted.
- Reserved DAGB registers are still named offsets. Removing or renumbering them would alter the visible register map and break alignment with hardware documentation/default headers.
- This file is generated-style hardware contract data. Manual edits risk desynchronizing offsets from masks/defaults and from the register database that produced the file.

## Unresolved Cross-Chunk References

- Line 2478 ends on `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; line 2479, outside this chunk, defines its `_BASE_IDX` companion.
- The rest of MMEA2 is outside this chunk, including `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS23`, remaining `ADDRDEC0` row/mapper selects, all `ADDRDEC1` and `ADDRDEC2` tables, IO/SDP/performance/EDC/DSM/error-status registers, and `mmMMEA2_EDC_CNT3`.
- Later chunks contain MMEA3/MMEA4 and many other MMHUB blocks, including PCTL, L1TLB, ATCL2, VML2, and VM shared blocks used heavily by `mmhub_v9_4.c`.
- Field meanings for all registers are outside this offset header and must be resolved through `mmhub_9_4_1_sh_mask.h`.
- Default/reset values are outside this offset header and must be resolved through `mmhub_9_4_1_default.h`.
- The closing `#endif` for `_mmhub_9_4_1_OFFSET_HEADER` is outside this chunk, so include-guard completeness cannot be verified from this range alone.


### chunk_20a77d2862aa_0002 lines 2479-4978

# Chunk Research: chunk_20a77d2862aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 2479-4978

## Scope

This chunk is a generated-style slice of the AMD MMHUB 9.4.1 register offset header. It contains C preprocessor register address constants only: no functions, structs, enums, storage definitions, includes, conditional compilation, or include-guard boundaries are visible in this range.

The slice defines 2,428 macros: 1,214 register offset macros and 1,214 companion `_BASE_IDX` macros. Almost every `_BASE_IDX` value is `1`; the visible exceptions are `mmMC_VM_XGMI_LFB_CNTL_BASE_IDX` and `mmMC_VM_XGMI_LFB_SIZE_BASE_IDX` at lines 4433 and 4435, both set to `0`.

The chunk starts mid-register pair: line 2478, just before this chunk, defines `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`, while line 2479 in this chunk defines only its `_BASE_IDX`. It ends mid-register pair as well: line 4978 defines `mmDAGB6_RDCLI_OARB_PENDING`, and its `_BASE_IDX` appears at line 4979 outside this chunk.

## APIs And Data Defined

The exported API is macro-only. Consumers include this header to obtain MMIO register offsets, then pair the offsets with `_BASE_IDX` selectors in SOC15-style register access helpers.

Visible macro convention:

- `mm<REGISTER>` gives the register offset within the selected MMHUB register base.
- `mm<REGISTER>_BASE_IDX` gives the base segment selector for the matching register offset.
- Address-block comments group generated offsets by hardware decoder block and document the physical block base address.

Major visible address blocks and register families:

- Tail of `mmhub_ea_mmeadec2` from lines 2479-2713. The range finishes MMEA2 address decode registers for `ADDRDEC0`, then covers `ADDRDEC1` and `ADDRDEC2` base addresses, masks, address config/select, column select, row/rank-map select, global address normalization, IO client/group maps, read/write priority controls, SDP arbitration and priority controls, latency/perf counter registers, EDC counters, DSM controls, clock gating, error state, and `ADDRDEC_SELECT`.
- Complete `mmhub_ea_mmeadec3` block at lines 2716-3183. This mirrors the MMEA2 shape for MMEA3, including DRAM and GMI client-to-group maps, priority/quantum controls, address normalization base/limit/offset triplets, DRAM/GMI hash and harvest controls, three address decoder windows, IO/SDP arbitration, latency/perf counters, EDC, DSM, clock gating, errors, and address decoder selection.
- Complete `mmhub_ea_mmeadec4` block at lines 3186-3653. This repeats the same memory-extender address and arbitration register pattern for MMEA4.
- `mmhub_pctldec0` at lines 3656-3831. This block exports PCTL power/deepsleep and register-save controls: MMHUB deepsleep controls and overrides, per-slice DAGB/DS busy and allow bits for slices 0-4, UTCL2 and slice RENG controls, RENG RAM index/data pairs, and STCTRL register-save plus exclusion-set registers for UTCL2 and slices 0-4.
- `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, and `mmhub_l1tlb_vml1prdec` at lines 3834-3873. These expose L1 TLB status registers 0-7 and L1 performance counter configuration/result registers.
- `mmhub_utcl2_atcl2dec` at lines 3876-3913. This exports ATC L2 control, cache data/status, cache invalidation/debug, miscellaneous status, memory power, clock gating, DSM, and group real-time-class registers.
- `mmhub_utcl2_vml2pfdec` at lines 3916-3973. This exports VM L2 control/status, dummy page fault control/address, protection fault control/status/address/default address, identity aperture and physical offset registers, real-time group, bank selection, parity, and clock gating controls.
- `mmhub_utcl2_vml2vcdec` at lines 3976-4383. This is the largest VM context section in the chunk. It defines context 0-15 control registers, context page-table range protection, VM invalidate request/ack/status/type registers for engines 0-17, per-engine address-range registers, and context 0-15 page table base/start/end address low/high pairs.
- `mmhub_utcl2_vmsharedpfdec`, `mmhub_utcl2_vmsharedvcdec`, and `mmhub_utcl2_vmsharedhvdec` at lines 4386-4585. These shared VM blocks cover NB MMIO/PCI/window registers, frame-buffer and system aperture settings, cacheable DRAM and local HBM windows, XGMI LFB controls, AGP aperture, L1 TLB shared control, per-VF FB size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls including VF controls, clock gating, active function ID, and XGMI GPUIOV enable.
- Performance counter blocks at lines 4588-4633. These define ATC L2 perf counter result registers and config/result controls, plus VM L2 perf counter config/result registers.
- Complete `mmhub_dagb_dagbdec5` block at lines 4636-4889. This block exports DAGB5 read and write client registers, read/write control paths, GMI/address/data DAGB routing controls, burst and lazy-timer controls, L1TLB/ATCVM clock gating, VC0-VC7 controls, TLB/data/misc credits, pending-state registers, DBUS pending registers, FIFO full/empty state, perf counters, and reserved offsets 0-13.
- Beginning of `mmhub_dagb_dagbdec6` at lines 4892-4978. The visible part covers DAGB6 read clients 0-15, read control, GMI/address DAGB controls, burst/lazy timers, clock gating, VC0-VC7 controls, TLB credit, and the first read-client pending registers through `mmDAGB6_RDCLI_OARB_PENDING`.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map order: address-block comments introduce a block, followed by monotonically advancing offset macros and their immediate `_BASE_IDX` companions.

Driver control flow is affected indirectly. Runtime code can use these macros to compute register addresses for MMHUB programming, diagnostics, power management, page-table setup, TLB invalidation, fault handling, performance counters, and DAGB traffic/credit controls. Any branch or loop over instances would live in consuming AMDGPU code, not in this header.

## State Model

The chunk models hardware register state as compile-time constants. It does not allocate or mutate software state.

Important state domains represented by the offsets:

- MMEA2/MMEA3/MMEA4 memory-extender state: DRAM/GMI routing, address normalization, address decode windows, hash/harvest configuration, arbitration, priorities, EDC, DSM, and error counters.
- PCTL state: deepsleep, power-gating ignore controls, slice and UTCL2 register-save state, RENG controls, and associated save-exclusion registers.
- VM and TLB state: L1/L2 TLB status, context controls, page-table base/start/end ranges, invalidation engines, protection fault capture, dummy page fault capture, cache parity, IOMMU, ATS, and shared aperture windows.
- Performance state: ATC L2, VM L1, VM L2, MMEA, and DAGB performance counter configuration/result offsets.
- DAGB state: read/write client assignment, VC controls, pending queues, FIFO fullness, credits, snoop overrides, and reserved DAGB offsets.

The two visible base-index `0` macros for `mmMC_VM_XGMI_LFB_*` differ from the dominant base-index `1` pattern. This may indicate that those XGMI LFB registers are accessed through a different base segment than the surrounding shared VM registers.

## Dependencies And Consumers

This file depends only on the C preprocessor. There are no visible includes in this chunk, but the file-level include guard appears before this line range.

Likely consumers are AMDGPU MMHUB 9.4.1 initialization, VM, fault, debug, power-management, and register-table code that include generated ASIC register headers. In typical AMDGPU register access, offset headers like this are paired with matching bitfield headers such as `mmhub_9_4_1_sh_mask.h` and helper macros that combine a base index and an offset into an MMIO address.

The register names reference hardware domains whose behavior is defined outside this chunk: MMHUB EA/MMEA blocks, PCTL, VML1/VML2, ATCL2, shared VM aperture logic, IOMMU/ATS, XGMI, GPUIOV, and DAGB. This chunk provides numeric addresses only, not field layouts or semantic constraints.

## Risks

- Because this is generated register-map data, a wrong numeric offset or `_BASE_IDX` value would compile cleanly but could direct driver reads/writes to the wrong hardware register.
- The line range begins and ends in the middle of macro pairs. Chunk-local validation that assumes every offset has a visible `_BASE_IDX` companion, or vice versa, would report false positives at lines 2479 and 4978.
- The repeated MMEA3/MMEA4 and DAGB5/DAGB6 instance patterns are easy to mechanically compare, but small intentional deviations may be meaningful hardware differences. Deduplicating or refactoring this generated header would be risky.
- Reserved macros such as `mmDAGB5_RESERVE0` through `mmDAGB5_RESERVE13` expose addresses without semantic field names. Consumers should avoid treating them as stable functional controls unless the hardware spec or adjacent generated mask header gives meaning.
- The two base-index `0` XGMI LFB definitions are outliers inside a base-index `1` region. Any code assuming a single base index for the whole visible shared VM section could address those registers incorrectly.

## Unresolved Cross-Chunk References

- The `mmhub_ea_mmeadec2` block starts before this chunk at line 2246, and the first visible macro in this chunk is only the `_BASE_IDX` half for `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; its offset macro is at line 2478.
- Earlier MMEA2 registers before line 2479 are needed to understand the complete MMEA2 DRAM/GMI/address-normalization layout and to compare MMEA2 fully against MMEA3/MMEA4.
- The file-level header guard, copyright, and opening `mmhub_dagb_dagbdec0` through earlier DAGB/MMEA blocks are outside this chunk.
- The `mmhub_dagb_dagbdec6` block continues after line 4978 with `mmDAGB6_RDCLI_OARB_PENDING_BASE_IDX`, `mmDAGB6_RDCLI_OSD_PENDING`, write-client registers, write controls, credits, perf counters, and reserves. A full DAGB6 analysis requires the next chunk.
- Matching shift/mask definitions for the visible registers are not present here. Field-level semantics must be resolved from the corresponding MMHUB 9.4.1 mask header or hardware documentation.


### chunk_7b26f36efb05_0003 lines 4979-7454

# Chunk Research: chunk_7b26f36efb05_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 4979-7454

## Scope

This chunk is a generated AMDGPU MMHUB 9.4.1 register-offset header slice. It contains only preprocessor constants: each visible register offset macro is paired with a `_BASE_IDX` macro, and every `_BASE_IDX` value in this range is `1`.

The line range starts in the middle of the `mmhub_dagb_dagbdec6` address block, covers complete blocks for `mmhub_dagb_dagbdec7`, `mmhub_ea_mmeadec5`, `mmhub_ea_mmeadec6`, `mmhub_ea_mmeadec7`, `mmhub_pctldec1`, and several instance-1 L1/L2 VM blocks, then ends in the middle of `mmhub_utcl2_vml2vcdec:1`. The visible numeric offset range is `0x30ab` through `0x3a9f`.

## APIs And Macros Defined

- `mmDAGB6_*` tail macros cover the end of DAGB6 read-client pending state, all DAGB6 write-client offsets, write control, GMI control, address/data DAGB burst and lazy timer controls, clock-gating controls, virtual-channel write controls, write credits, pending-state probes, FIFO status, perf counters, and reserved offsets from `0x30ab` to `0x30ff`.
- `mmDAGB7_*` defines a complete DAGB7 decoder block at base address `0x74400`, with read clients `RDCLI0` through `RDCLI15`, read control and pending status, write clients `WRCLI0` through `WRCLI15`, write control and pending status, DAGB delay/misc/FIFO/credit state, perf counters, and reserves from offsets `0x3100` through `0x317f`.
- `mmMMEA5_*`, `mmMMEA6_*`, and `mmMMEA7_*` define three complete MMEA decoder instances at base addresses `0x74a00`, `0x74f00`, and `0x75400`. Each instance includes DRAM/GMI/IO client-to-group maps, read/write group burst, lazy, CAM, priority, urgency, and quantization registers; address normalization and DRAM/GMI hole controls; address decoder bank/hash/harvest controls; address-decode register sets 0 through 2; SDP arbitration/priority/credit/tag reserve controls; latency/perf/EDC/DSM/error/misc controls; and `ADDRDEC_SELECT`.
- `mmPCTL1_*` defines the PCTL1 block at base address `0x76300`, including MMHUB deep-sleep and power-gating overrides, slice 0 through 4 DAGB busy/deep-sleep allow state, UTCL2 and slice misc controls, register-engine execute/index/data registers, and save/restore register range and exclusion-set offsets for UTCL2 plus slices 0 through 4.
- `mmVML1_1_*` defines L1 TLB status registers for TLB0 through TLB7 at base address `0x76500`.
- `mmVML1PL1_*` defines L1 perf-counter configuration and result-control offsets at base address `0x76580`.
- `mmVML1PR1_*` defines L1 perf-counter low/high result offsets at base address `0x765c0`.
- `mmATCL2_1_*` defines ATC L2 control/status/debug/perf-counter, fault, and group round-trip class offsets at base address `0x76600`.
- `mmVML2PF1_*` defines VML2 page-fault controls and status at base address `0x76700`, including retry-address, fault-address, default-page address, interrupt, page-fault count, walker debug, and clock-gating controls.
- `mmVML2VC1_*` begins the VML2 virtual-context block at base address `0x76800`. This chunk includes VM context control registers for contexts 0 through 15, context-disable state, invalidate engine sem/request/ack registers for engines 0 through 17, invalidate address ranges for engines 0 through 17, context page-table base addresses for contexts 0 through 15, and page-table start addresses for contexts 0 through 10 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor exposes constants to other AMDGPU driver sources and generated register access helpers.

The only visible structure is generated ordering by address block and ascending register offset. Consumers typically pass these `mm...` constants through AMDGPU register access macros such as `SOC15_REG_ENTRY`, `RREG32_SOC15`, `WREG32_SOC15`, or related helpers outside this header; those consumers determine any runtime sequencing, polling, or write ordering.

## State And Data Effects

This header does not allocate storage, emit code, or mutate state by itself. Its state effect is compile-time binding of symbolic register names to MMHUB 9.4.1 offset values and base-index selectors.

The constants are hardware-facing. Incorrect values would redirect reads or writes to the wrong MMHUB registers. In this chunk, that risk spans high-impact state such as DAGB client arbitration, MMEA address decoding, PCTL deep-sleep/register-save controls, ATC/VML1/VML2 status, page-fault handling, TLB invalidation, and VM context page-table base/start addresses.

## Dependencies

- The file-level include guard and license header are defined before this chunk.
- Register fields, masks, shifts, and reset defaults are not defined here. Related generated files such as `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h` are needed to interpret bit layout and default values for these offsets.
- AMDGPU register access code depends on these names having the expected `mm` prefix and matching `_BASE_IDX` partners. Local searches show direct users of the MMEA5/6/7 EDC and error-status offsets in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, via `SOC15_REG_ENTRY(MMHUB, 0, mmMMEA*_...)`.
- The `_BASE_IDX` value `1` is meaningful to the SOC15/MMIO register address translation layer outside this file. This chunk assumes the caller combines the offset and base index using the AMDGPU register framework rather than treating the offset as a raw byte address.
- The address-block comments give byte-like block bases, while the macro values are register offsets in the generated AMD register namespace. The relationship between block base comments and macro offsets is resolved by generated tooling and SOC15 address translation outside this chunk.

## Risks And Invariants

- The chunk begins mid-block: line 4979 is `mmDAGB6_RDCLI_OARB_PENDING_BASE_IDX`, whose matching offset macro is in the previous chunk. Any per-file merger must reconcile this orphaned `_BASE_IDX` with the preceding line range.
- The chunk ends mid-block at `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32`; the matching `_BASE_IDX`, context 10 high word, remaining contexts, end-address registers, and later VML2VC1 state continue in the next chunk.
- The header is generated and highly repetitive. Manual edits are risky because register names, offsets, and `_BASE_IDX` pairs must stay aligned exactly.
- Most offset macros advance monotonically in visible register order, but there are intentional gaps and reserved ranges. Consumers should not infer contiguous valid hardware state from numeric continuity alone.
- `MMEA5`, `MMEA6`, and `MMEA7` are structurally parallel. Divergence between instances may be hardware-defined, but accidental drift would be easy to miss in review because of the repeated macro pattern.
- `PCTL1` names encode UTCL2 and slice-specific register-save ranges. Incorrect offsets here could affect suspend/resume or power-management save/restore behavior rather than immediately failing at compile time.
- `VML2VC1` exposes many context and invalidate-engine registers by ordinal. Off-by-one errors would likely compile cleanly but target the wrong VM context or invalidate engine.

## Unresolved Cross-Chunk References

- The earlier part of `mmhub_dagb_dagbdec6`, including `mmDAGB6_RDCLI_OARB_PENDING`, is in the previous chunk.
- The continuation of `mmhub_utcl2_vml2vcdec:1`, including the `_BASE_IDX` partner for the final visible macro and later VML2VC1 page-table start/end and related VM registers, is in the next chunk.
- File-level consumers that configure MMHUB 9.4.1 VM contexts, TLB invalidation, PCTL power states, and DAGB/MMEA routing are outside this line range.
- Bitfield semantics for every offset in this chunk require the corresponding shift/mask header; reset/default semantics require the corresponding default header.
- Hardware-generation provenance for the address-block layout is not visible in this repository slice; the chunk should be treated as generated register metadata rather than hand-authored driver logic.


### chunk_8caeb93f9f36_0004 lines 7455-7789

# Chunk Research: chunk_8caeb93f9f36_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 7455-7789

## Scope

This chunk is the tail of the generated AMD MMHUB 9.4.1 register-offset header. It contains preprocessor constants only: `mm...` register-offset macros, paired `mm..._BASE_IDX` macros, address-block comments, and the closing `#endif` for `_mmhub_9_4_1_OFFSET_HEADER`. There are no functions, structs, enums, runtime branches, or local includes in this range.

The visible register families are all MMHUB/UTCL2-related and mostly expose the `...1` hardware instance/register-bank names. The first line starts on a dangling `_BASE_IDX` companion for a macro whose offset definition is in the previous chunk.

## APIs and Definitions

The public API surface is the set of C preprocessor macros consumed by AMDGPU register access code:

- `mmVML2VC1_VM_CONTEXT*_PAGE_TABLE_START_ADDR_*` and `_END_ADDR_*` provide VM context page-table aperture start/end register offsets for contexts 10-15 at the start boundary and contexts 0-15 for end-address registers.
- `mmVMSHAREDPF1_*` defines PF/shared northbridge, PCI, DRAM top, FB offset, system aperture default address, steering, virtualization reset, memory power, cacheable DRAM, local HBM, XGMI LFB, and cacheability-control offsets.
- `mmVMSHAREDVC1_*` defines shared virtual-context frame-buffer, AGP, system aperture, and L1 TLB control offsets.
- `mmVMSHAREDHV1_*` defines hypervisor/SR-IOV-oriented offsets: per-VF FB size/offset registers for VF0-VF15, IOMMU controls, four MARC base/relocation/length register groups split into low/high halves, global and per-VF PCIe ATS controls, UTCL2 clock gating control, active function ID, and XGMI GPUIOV enable.
- `mmATCL2PFCNTR1_*` exposes ATC L2 performance counter low/high result registers.
- `mmATCL2PFCNTL1_*` exposes ATC L2 performance counter configuration and result-control registers.
- `mmVML2PL1_*` exposes VM L2 performance counter configuration registers 0-7 plus result-control.
- `mmVML2PR1_*` exposes VM L2 performance counter low/high result registers.

Every visible `_BASE_IDX` value is `1`, matching the generated register-base aperture used by the SOC15 register access framework for these MMHUB 9.4.1 offsets.

## Control Flow

There is no executable control flow in this chunk. Consumers select these macros at compile time and pass the numeric offsets to register accessor helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, or `SOC15_REG_OFFSET` in driver code.

The only ordering is hardware-layout ordering: address-block comments group contiguous register decode ranges, and many macro names form repeated indexed sequences for VM contexts, VFs, MARC windows, and performance counters. That ordering is data layout, not C execution.

## State

This chunk represents static hardware register identity:

- Offset values run from the tail of `0x3a9f`/`0x3aa0`-adjacent `VML2VC1` page-table start-address registers through `0x3b91` for `VML2PR1` performance-counter results.
- Register values are not stored here; the macros identify MMIO register indices only.
- Runtime hardware state controlled through these offsets includes VM page-table aperture bounds, PF/VC aperture programming, SR-IOV VF frame-buffer sizing, MARC mappings, ATS/IOMMU behavior, active function selection, XGMI GPUIOV enablement, and ATC/VM L2 performance counter state.
- The closing include guard at line 7789 ends the entire offset header, so later chunks cannot add more definitions for this file.

## Dependencies

This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` alongside `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h`. The offset header supplies addresses; the sibling mask/shift header supplies bitfield interpretation; the default header supplies reset/default values.

The visible macros depend on AMDGPU/SOC15 register-access conventions. Accessors combine an IP block such as `MMHUB`, an instance number, the `mm...` offset, and sometimes a dynamic offset for hub instances. In `mmhub_v9_4.c`, the driver often programs `...0` register names plus `hubid * MMHUB_INSTANCE_REGISTER_OFFSET`; these `...1` definitions are the generated companion aliases for the second register bank/address block.

Field-level semantics are external to this chunk. For example, `VMSHAREDHV1_MC_VM_FB_SIZE_OFFSET_VF*` fields and `VMSHAREDHV1_VM_IOMMU_MMIO_CNTRL_1` masks are defined in `mmhub_9_4_1_sh_mask.h`, not here.

## Risks

- Manual edits are high risk because these constants mirror ASIC register decode tables; a one-value drift can redirect MMIO reads or writes to the wrong hardware register.
- Line 7455 is only `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32_BASE_IDX`; the corresponding offset macro is outside this chunk, so a standalone parser would see an incomplete pair unless it merges the prior chunk.
- The repeated VF0-VF15 and context0-context15 patterns are susceptible to generator or copy/paste errors that would still compile but corrupt virtualization, page-table aperture, or ATS programming.
- These definitions are address-only. Code that uses them without the matching `_sh_mask.h` masks can misprogram bitfields even when it targets the correct register.
- The `...1` aliases may look unused in local driver scans because `mmhub_v9_4.c` often reaches the second hardware instance by adding `MMHUB_INSTANCE_REGISTER_OFFSET` to `...0` macros. Removing apparently unused aliases would still break source compatibility for callers or generated-table users that reference the explicit instance-1 names.
- The final `#endif` means this chunk owns header closure; any merge that drops or duplicates it would break inclusion of the whole generated offset file.

## Unresolved Cross-Chunk References

- Previous chunk: complete `VML2VC1` page-table start-address series, including `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32`, contexts 0-9 start-address registers, and the address-block comment for the `VML2VC1` region.
- External sibling headers: `mmhub_9_4_1_sh_mask.h` for field masks/shifts and `mmhub_9_4_1_default.h` for default values of many of these registers.
- Driver integration: full usage policy is in `amdgpu/mmhub_v9_4.c` and related MMHUB code, especially where instance-0 offsets plus dynamic hub offsets stand in for explicit `...1` aliases.

