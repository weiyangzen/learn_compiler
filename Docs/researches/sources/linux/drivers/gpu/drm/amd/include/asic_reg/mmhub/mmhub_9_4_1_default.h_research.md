# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7f2203dedebb_0001: lines 1-2931
- chunk_554fbecb9a51_0002: lines 2932-3933

## Synthesized Findings

### chunk_7f2203dedebb_0001 lines 1-2931

# Chunk Research: chunk_7f2203dedebb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`
Line range: 1-2931

## Scope

This chunk is the first slice of a generated AMDGPU MMHUB 9.4.1 default-register header. It contains the AMD/MIT-style license, include guard opening, address-block comments, and preprocessor constants of the form `mm<REGISTER>_DEFAULT` mapping MMHUB register symbols to their hardware reset/default values.

There are no C functions, structs, enums, includes, variables, or executable statements in this range. The visible API is entirely macro-based. The chunk covers:

- Full `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec7` blocks, defining `mmDAGB0_*` through `mmDAGB7_*` defaults.
- Full `mmhub_ea_mmeadec0` through `mmhub_ea_mmeadec4` blocks, defining `mmMMEA0_*` through `mmMMEA4_*` defaults.
- The beginning and most of `mmhub_ea_mmeadec5`, defining `mmMMEA5_*` defaults through `mmMMEA5_SDP_VCC_RESERVE0_DEFAULT`.
- Full `mmhub_pctldec0`, L1 TLB, UTCL2 ATC/L2, VM L2 page-fault/context, shared PF/VC/HV, and performance-counter default blocks visible between the MMEA groups.

The requested range ends in the middle of `mmhub_ea_mmeadec5`; later `mmMMEA5_*` tail defaults are outside this chunk.

## APIs And Data Defined

The exported API surface is a large set of globally visible C preprocessor macros. In this line range there are 2,826 `#define` constants. They use the generated naming contract:

- `mmDAGB<N>_<REGISTER>_DEFAULT` for DAGB read/write client, virtual-channel, credit, pending, reserve, and performance defaults.
- `mmMMEA<N>_<REGISTER>_DEFAULT` for memory-addressing, DRAM/GMI/IO arbitration, address normalization/decoding, SDP, DSM, EDC, and performance defaults.
- `mmPCTL0_<REGISTER>_DEFAULT` for MMHUB power/deep-sleep, slice, save/restore, and RENG RAM defaults.
- `mmVML1*`, `mmATCL2*`, `mmVML2*`, and `mmVMSHARED*` defaults for L1/L2 virtual memory, ATC, invalidation, aperture, IOMMU/ATS, MMIO, frame-buffer, HBM, XGMI, and performance-counter registers.

Major repeated default patterns visible in this chunk include:

- DAGB blocks: 16 read clients and 16 write clients default to `0xfe5fe0f9`; read/write virtual-channel controls default to `0xff2ff082`; FIFO/pending/performance counters default mostly to zero; reserve registers default to `0xffffffff`; read/write control, GMI, burst, lazy timer, clock-gating, TLB credit, data credit, and misc credit defaults are repeated per DAGB instance.
- MMEA blocks: DRAM, GMI, and IO client-to-group, group-to-VC, lazy, CAM, page burst, priority age/queue/fixed/urgency, urgency masking, and priority quantum defaults; address-normalization base/limit/offset defaults; address-decoder bank/misc/hash/harvest defaults; repeated address decoder 0-2 chip-select, mask, configuration, column select, and row-mask defaults; SDP arbitration, priority, credits, reserves, request control, misc, latency sampling, EDC, DSM, and performance defaults.
- PCTL block: MMHUB deep-sleep defaults, slice-level DAGB busy/deep-sleep allow defaults for slices 0-4, UTCL2 and slice misc defaults, RENG execute/index/data defaults, and register-save range/exclusion defaults.
- VM blocks: L1 TLB status defaults, L1/L2 perf counter defaults, ATC L2 controls/status/cache/DSM defaults, VM L2 controls and fault/default-address registers, context control for contexts 0-15, invalidation sem/request/ack registers for engines 0-17, context page-table base/start/end low/high registers, shared aperture/MMIO/FB/HBM/XGMI settings, VF frame-buffer size offsets for VFs 0-15, IOMMU control and PCIe ATS per-VF defaults.

The constants are raw 32-bit hexadecimal values as emitted by the hardware register generator. The header does not define the corresponding register offsets, field masks, shifts, legal enum values, access types, or sequencing rules.

## Control Flow

There is no local runtime control flow. Inclusion of this header only makes macros available to C translation units.

Expected consuming flow outside this chunk is:

1. Include this default header alongside the matching MMHUB 9.4.1 offset and shift/mask headers.
2. Select a register address macro from `mmhub_9_4_1_offset.h`.
3. Use a `mm*_DEFAULT` macro as a reset comparison value, register table initializer, or default programming value in AMDGPU MMHUB bring-up, reset, diagnostics, or register dump paths.
4. Use matching shift/mask definitions when code needs to interpret or modify individual fields rather than treating these defaults as opaque register words.

This chunk itself does not perform MMIO reads or writes and does not encode loops, conditionals, polling, interrupt handling, or fault handling.

## State And Data Effects

The chunk has no storage and directly changes no software or hardware state. Its constants describe the expected default state of several MMHUB hardware blocks:

- DAGB request dispatch, read/write clients, TLB/virtual-channel credits, pending signals, FIFO state, and performance counters.
- MMEA DRAM/GMI/IO arbitration, address normalization, address decoding, hashing, harvesting, SDP routing, EDC/DSM, and performance state.
- MMHUB power/deep-sleep controls, per-slice deep-sleep permissions, RENG RAM access defaults, and save/restore register ranges.
- L1/L2 VM translation, ATC L2, fault reporting, dummy/default page fault behavior, context control and page-table bounds, TLB invalidation engines, shared aperture layout, IOMMU/ATS virtualization controls, and performance counters.

If consumer code uses these macros to program hardware, the data effects are external to this header and depend on the MMIO write sites. A wrong default value can silently alter memory translation, address decode, arbitration, clock/power behavior, or virtualization/fault reporting.

## Dependencies

- The direct language dependency is the C preprocessor and include-guard convention `_mmhub_9_4_1_DEFAULT_HEADER`.
- The constants depend on AMD MMHUB 9.4.1 generated register metadata; semantic correctness cannot be inferred from the macro names alone.
- Consumers need companion generated headers in the same directory, especially `mmhub_9_4_1_offset.h` for register addresses and `mmhub_9_4_1_sh_mask.h` for bitfield packing/decoding.
- The file shares macro names such as `mmDAGB0_RDCLI0_DEFAULT` with other MMHUB default headers for different ASIC/IP versions. Include selection must be ASIC-specific to avoid conflicting definitions or programming a register set with defaults from the wrong MMHUB revision.
- Runtime dependencies are indirect: AMDGPU MMHUB initialization, VM, fault, reset, power-management, and diagnostic code may consume these macros through generated register tables or explicit register helper calls.

## Risks And Invariants

- This is generated hardware interface data. Small numeric edits are high risk because they may compile cleanly while changing MMIO programming semantics.
- Macro spelling is part of the API. Renaming, normalizing, or deduplicating the repeated `mmDAGB<N>`, `mmMMEA<N>`, context, engine, slice, or VF families can break generated consumers.
- The repeated instance patterns are intentional. DAGB0-7 are mostly symmetric, MMEA0-5 are mostly symmetric, contexts 0-15 and invalidation engines 0-17 are explicit macro families, and per-VF ATS/FB defaults are explicit. Consumers may rely on these generated names rather than arrays.
- Many defaults are zero, but zeros are not necessarily "unused"; they can represent reset state for page-table addresses, apertures, invalidation semaphores, fault addresses, and perf counters.
- Full-word values such as `0xffffffff`, `0xfffffffe`, `0xfffff000`, and packed patterns such as `0x87654321`, `0xa9876543`, `0xe4e4e4e4`, `0x3f3f3f3f`, and `0x7f7f7f7f` should be treated as hardware-specified bit patterns, not formatting noise.
- This default header does not prove whether a register is safe to write. Some registers represented here look like status, counters, pending flags, acknowledgements, or performance results; consumers must consult access semantics from other generated metadata or hardware docs before writing a default value.
- The include guard opens in this chunk but does not close here, because the file continues beyond line 2931.

## Unresolved Cross-Chunk References

- Lines after 2931 continue the `mmhub_ea_mmeadec5` block. The current chunk ends at `mmMMEA5_SDP_VCC_RESERVE0_DEFAULT`; `mmMMEA5_SDP_VCC_RESERVE1_DEFAULT`, `mmMMEA5_SDP_VCD_RESERVE*`, `mmMMEA5_SDP_REQ_CNTL_DEFAULT`, `mmMMEA5_MISC_DEFAULT`, latency sampling, performance counter, EDC/DSM, and later MMEA5 tail defaults begin in the next chunk.
- The remainder of the source file after MMEA5 is not visible here, so this report cannot cover later address blocks, the include-guard closing line, or any final generated metadata.
- The matching `mmhub_9_4_1_offset.h` and `mmhub_9_4_1_sh_mask.h` are outside this chunk. They are needed to map these default words to offsets and fields.
- Consumer call sites are outside this chunk. This report cannot determine which of these defaults are actively used by AMDGPU initialization versus only carried as generated reference data.


### chunk_554fbecb9a51_0002 lines 2932-3933

# Chunk Research: chunk_554fbecb9a51_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`
Line range: 2932-3933

## Scope

This chunk is the final 1,002-line slice of the generated MMHUB 9.4.1 default-value header. It contains C preprocessor `#define` constants only: no functions, structs, enums, inline helpers, executable statements, or local includes appear in the range. The chunk ends with the header guard's closing `#endif`.

The visible API is a table of reset/default values for MMHUB registers. Consumers pair these `_DEFAULT` constants with register address macros from `mmhub_9_4_1_offset.h` and field masks from `mmhub_9_4_1_sh_mask.h`. The only direct C consumer found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes all three generated MMHUB 9.4.1 headers.

## APIs And Data Defined

The chunk exports default-value macros for these address blocks:

- Tail of `mmhub_ea_mmeadec5` at lines 2932-2956: remaining MMEA5 SDP reserve/request, misc, latency sampling, perf counter, EDC, DSM, CGTT clock, error status, and address decoder selection defaults.
- `mmhub_ea_mmeadec6` at lines 2959-3192: 233 `mmMMEA6_*_DEFAULT` macros for DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy/CAM/page-burst controls, priority aging/queueing/fixed/urgency/quantum values, address normalization, DRAM/GMI hash and harvest controls, address decoder instances 0-2, SDP arbitration/credits/reserves, perf counters, EDC/DSM controls, clock gating, error status, and address decoder selection.
- `mmhub_ea_mmeadec7` at lines 3195-3428: 233 `mmMMEA7_*_DEFAULT` macros with the same structure and values as MMEA6, but for the next MMEA decoder instance.
- `mmhub_pctldec1` at lines 3431-3518: 87 `mmPCTL1_*_DEFAULT` macros for MMHUB deep-sleep controls, per-slice busy/deep-sleep allowance, UTCL2/slice misc values, RENG execute/RAM access defaults, and state-control register-save ranges/exclusion sets for UTCL2 plus slices 0-4.
- `mmhub_l1tlb_vml1dec:1`, `mmhub_l1tlb_vml1pldec:1`, and `mmhub_l1tlb_vml1prdec:1` at lines 3521-3543: L1 TLB status defaults for TLB0-7, TMZ control, L1 perf-counter configuration, result control, and counter result low/high registers.
- `mmhub_utcl2_atcl2dec:1` at lines 3546-3564: ATC L2 control, cache data, status, clock-gating, memory power, DSM index/control, and MM group real-time class defaults.
- `mmhub_utcl2_vml2pfdec:1` at lines 3567-3595: VM L2 global controls, status, dummy-page fault controls, protection-fault controls/status/address/default-address registers, identity aperture registers, context physical offset, bank select reserved CID values, cache parity, and clock gating.
- `mmhub_utcl2_vml2vcdec:1` at lines 3598-3801: VM context controls for contexts 0-15, context disable default, invalidate-engine sem/request/ack/address-range defaults for engines 0-17, and page-table base/start/end address defaults for contexts 0-15.
- `mmhub_utcl2_vmsharedpfdec:1` at lines 3804-3826: shared VM physical-function aperture, PCI, DRAM, frame-buffer offset, steering, reset, memory power, cacheable DRAM, local HBM, APT, and XGMI LFB defaults.
- `mmhub_utcl2_vmsharedvcdec:1` at lines 3829-3837: shared VM virtual-context frame-buffer, AGP, system aperture, and L1 TLB control defaults.
- `mmhub_utcl2_vmsharedhvdec:1` at lines 3840-3903: hypervisor/shared virtualization defaults for per-VF FB size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls for PF and VFs 0-15, UTCL2 clock gating, active function ID, and XGMI GPUIOV enable.
- Final perf-counter blocks at lines 3906-3931: ATC L2 perf-counter result/config defaults and VM L2 perf-counter config/result defaults.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants that influence consuming code only after preprocessing.

Typical consuming flow:

1. MMHUB 9.4 code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and this `mmhub_9_4_1_default.h`.
2. Driver code selects register addresses from the offset header, composes or starts from default values from this header, optionally adjusts fields using mask/shift macros, then programs MMIO via AMDGPU register access helpers.
3. Runtime logic in C decides when to initialize VM contexts, invalidate TLBs, configure apertures, handle faults, or read RAS/EDC state. This chunk itself only supplies the numeric reset/default values used by those paths.

The main visible repeated patterns are instance-indexed rather than branch-driven: MMEA6/MMEA7 address decoder instances, VM contexts 0-15, invalidate engines 0-17, TLB instances 0-7, slices 0-4, MARC windows 0-3, and virtual functions 0-15.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state defaults for:

- MMEA request routing and arbitration across DRAM, GMI, and IO paths.
- MMEA address normalization, address decode, hash, harvest, and chip-select mapping.
- MMHUB power, clock-gating, deep-sleep, RENG, register-save, EDC, DSM, misc, and perf-counter state.
- UTCL2 ATC/VM L2 cache, translation, page-table, invalidation, and fault-handling state.
- Shared VM apertures for frame buffer, AGP/system ranges, cacheable DRAM, local HBM, XGMI, GPUIOV, IOMMU, ATS, and per-VF virtualization configuration.

The important state implication is indirect: if a default macro is wrong, callers can program incorrect MMHUB hardware state even though this header has no executable behavior. For example, a bad VM context default, invalidate request default, aperture bound, or protection-fault control value could affect address translation, TLB invalidation, fault reporting, or virtualization isolation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` directly includes this file with the matching offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` is the matching source for the non-`_DEFAULT` `mm...` register address macros and base-index information. This chunk's macros do not carry addresses by themselves.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h` supplies field masks and shifts needed when a consumer starts with one of these defaults and updates individual fields.
- AMDGPU register helpers such as `SOC15_REG_ENTRY`, `WREG32_SOC15`, `RREG32_SOC15`, and field helpers are the likely runtime bridge from generated register metadata to MMIO access.
- Runtime searches show related non-default MMEA6 register names are used by `mmhub_v9_4.c` for EDC/RAS tables and status handling. VM L2, invalidation, and shared aperture programming paths are also outside this chunk and depend on matching register names from the offset header.

## Risks And Invariants

- Numeric fidelity is the central invariant. These are generated hardware contract constants; a single changed hex value may silently alter MMHUB routing, address decode, VM, power, or virtualization behavior.
- Macro spelling is part of the API. Token-pasting helpers, generated tables, and direct register code rely on exact names such as `mmVML2VC1_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32_DEFAULT`.
- Repeated instance families must remain aligned. Copy/paste mistakes across MMEA6/MMEA7, VM contexts 0-15, invalidate engines 0-17, slices 0-4, MARC windows 0-3, or VF controls 0-15 can compile cleanly while targeting the wrong hardware instance.
- The chunk starts mid-address-block. The first 25 visible `mmMMEA5_*` defaults are only the tail of `mmhub_ea_mmeadec5`; complete MMEA5 analysis requires the previous chunk.
- The chunk ends the file. Missing or misplaced `#endif` would affect every translation unit that includes this header.
- Many defaults are all-zero placeholders, but not all zero values mean "unused"; several nonzero defaults are visible for routing, priority, control, memory power, clock gating, fault control, local HBM end, request defaults, and perf-counter result control.
- Manual edits risk divergence from the authoritative ASIC register database and from the synchronized offset and mask headers.

## Unresolved Cross-Chunk References

- Lines before 2932 contain the include guard, file preamble, earlier address blocks, and the beginning of `mmhub_ea_mmeadec5`; this chunk only covers the tail of MMEA5.
- The matching offset definitions for every visible macro live in `mmhub_9_4_1_offset.h`, outside this chunk. Absolute MMIO addresses and base-index values cannot be derived from this chunk alone.
- Bitfield meanings for the numeric defaults require `mmhub_9_4_1_sh_mask.h`, outside this chunk. This report can identify register families and default values but not fully decode every bit without that companion file.
- Runtime programming and fault/invalidation flows are in `mmhub_v9_4.c` and common AMDGPU helpers, outside this generated header.
- The MMEA6/MMEA7 blocks likely mirror earlier MMEA decoder blocks in preceding chunks; consistency across MMEA0-7 cannot be fully checked from this range alone.

