# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2dcdfb04cef3_0001: lines 1-2579
- chunk_f0fb226055ec_0002: lines 2580-5027
- chunk_991ea751badf_0003: lines 5028-7372
- chunk_d7c36ddeb620_0004: lines 7373-9768
- chunk_2d007f3ff424_0005: lines 9769-12378
- chunk_adcafce1767a_0006: lines 12379-14864
- chunk_37dfdb6472ce_0007: lines 14865-17378
- chunk_b3dbd845f8f5_0008: lines 17379-19745
- chunk_87d98eb51d28_0009: lines 19746-22229
- chunk_3f2da25ffe5d_0010: lines 22230-24960
- chunk_47071892250f_0011: lines 24961-27602
- chunk_f871fe55df84_0012: lines 27603-30098
- chunk_5f722cee2470_0013: lines 30099-32538
- chunk_66092e04f148_0014: lines 32539-35066
- chunk_7eb8af97d82f_0015: lines 35067-36579

## Synthesized Findings

### chunk_2dcdfb04cef3_0001 lines 1-2579

# Chunk Research: chunk_2dcdfb04cef3_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 1-2579

## Scope

This chunk is the first slice of the GC 11.5.0 shift/mask header. It contains the AMD license, the opening include guard, and generated-style preprocessor definitions for SDMA0 register fields.

The range defines no C functions, structs, enums, storage objects, or executable statements. Its exported API is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, plus the include-guard macro `_gc_11_5_0_SH_MASK_HEADER`.

Within the requested range there are 2,114 `#define` lines: 1,057 field shift macros, 1,056 field mask macros, and one include-guard define. The shift/mask count is intentionally imbalanced because the chunk ends at line 2579 after `SDMA0_F32_CNTL__HALT__SHIFT`; the matching masks and remaining `SDMA0_F32_CNTL` fields begin immediately after this chunk.

## APIs And Data Defined

The macro API covers two visible SDMA0 address blocks:

- `gc_sdma0_sdma0dec` starts at line 27 and dominates the chunk. It defines SDMA0 public decode fields for engine control, status, queue setup, memory-interface behavior, interrupts, timestamps, and diagnostics.
- `gc_sdma0_sdma0hypdec` starts at line 2540. The visible part defines ucode access, broadcast ucode access, VM context address fields, active function ID, virtual reset request, VM command control, and the first field of `SDMA0_F32_CNTL`.

Important register groups in `gc_sdma0_sdma0dec`:

- Top-level engine fields: `SDMA0_DEC_START`, `SDMA0_F32_MISC_CNTL`, `SDMA0_UCODE_VERSION`, global timestamp low/high, `SDMA0_POWER_CNTL`, `SDMA0_CNTL`, `SDMA0_CNTL1`, and `SDMA0_FREEZE`.
- Status and diagnostics: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `SDMA0_FED_STATUS`, `SDMA0_AQL_STATUS`, `SDMA0_QUEUE_STATUS0`, `SDMA0_INT_STATUS`, error log, EDC counters/config/clear, ucode checksums, scratch RAM data/address, timestamp control, and public dummy registers.
- Memory and address behavior: `SDMA0_GB_ADDR_CONFIG`, readback version, physical address low/high, tiling/hash configuration, hole address low/high, HBM page config, base-address threshold, and global quantum.
- UTCL1 and virtual memory interfaces: `SDMA0_UTCL1_CNTL`, watermarks, timeout, page fields, read/write status, invalidation controls, read/write XNACK fields, TLBI/GCR control, and relax-ordering LUT fields.
- Atomic and copy-engine behavior: atomic control/pre-op fields, CE control, chicken bits, chicken bits 2, clock-gating status, CRD control, and RLC CGCG control.
- Queue reset/status fields: `SDMA0_QUEUE_RESET_REQ` provides reset request, ready, hang, and active bits for queues 0-7.

The chunk also defines eight repeated queue blocks, `SDMA0_QUEUE0_*` through `SDMA0_QUEUE7_*`. Each queue block has the same generated shape:

- Ring buffer control and pointer fields: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, read/write pointer low/high, read-pointer writeback address high/low, write-pointer polling address high/low, and AQL control.
- Indirect buffer fields: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, and `PREEMPT`.
- Context and scheduling fields: `CONTEXT_STATUS`, `DOORBELL`, `DOORBELL_OFFSET`, `CSA_ADDR_LO/HI`, `SCHEDULE_CNTL`, `SKIP_CNTL`, `MINOR_PTR_UPDATE`, and `RB_PREEMPT`.
- Mid-command state: `MIDCMD_DATA0` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.

`SDMA0_QUEUE*_DOORBELL_LOG` appears as a register comment for each queue, but no shift or mask macros are emitted for it in this chunk.

## Control Flow

There is no runtime control flow. The only preprocessor control flow is the file-level include guard opened at lines 23-24; its closing `#endif` is outside this chunk.

The generated ordering is data-table ordering rather than executable ordering:

1. License and include-guard prologue.
2. SDMA0 public decode field definitions.
3. Eight repeated queue field-definition groups.
4. Start of SDMA0 hypervisor decode field definitions.
5. Chunk boundary in the middle of the `SDMA0_F32_CNTL` field list.

Runtime control flow is in consumers that include this header and use the macros with AMDGPU register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO registers, allocate memory, mutate driver state, take locks, or perform I/O.

The constants indirectly affect hardware state when used by consumer code to compose or decode register values. In this range, incorrect constants could affect SDMA0 engine start/stop, power and clock gating, interrupt enables/status decoding, queue ring and IB programming, doorbell handling, VM context control, SR-IOV function reset state, UTCL1 invalidation/XNACK behavior, queue preemption, and diagnostics.

Many masks cover full 32-bit register values or aligned GPU-address fragments, for example `*_DATA_MASK`, `*_ADDR_MASK`, `*_OFFSET_MASK`, and queue base/pointer masks. Other masks are single-bit control/status flags or packed multi-bit fields. Consumers must pair each mask with its matching shift; the header does not enforce this pairing at compile time.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h` supplies the matching GC 11.5.0 register offset macros. This file supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc/gc_11_5_0_offset.h` and this shift/mask header, and uses AMDGPU field helpers to set and decode GCVM fields from the same ASIC generation.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and SOC15 read/write helpers are external consumers of this naming convention. They depend on exact macro spellings like `<REG>__<FIELD>__SHIFT` and `<REG>__<FIELD>_MASK`.
- SDMA and VM management code elsewhere in AMDGPU is the likely consumer of the SDMA0-specific queue, control, interrupt, VM, and hypervisor fields visible here.
- Hardware register-database generation is an external source of truth. The local header shape indicates generated metadata, but this chunk alone cannot prove field semantics beyond the names, shifts, and masks.

## Risks And Invariants

- Boundary risk: the chunk ends inside `SDMA0_F32_CNTL`. Line 2579 defines only `SDMA0_F32_CNTL__HALT__SHIFT`; the remaining shifts and all masks for that register are in the next chunk.
- Header-integrity risk: the include guard opens in this chunk, but the closing `#endif` is far outside the range. This chunk is not a standalone compilable header slice.
- Pairing invariant: each field normally has both a `__SHIFT` and `_MASK` macro. The only visible imbalance is caused by the line-range boundary at `SDMA0_F32_CNTL`.
- Repetition risk: queue blocks 0-7 are nearly identical. Generation, copy, or review mistakes are easy to miss because names differ mainly by queue number.
- Empty-register-comment risk: `SDMA0_QUEUE*_DOORBELL_LOG` comments have no emitted field macros. Consumers cannot use field helpers for these comments unless definitions exist in another generated file or the register has no named fields.
- Reserved-field risk: several registers expose `RESERVED` masks. Driver code should avoid writing arbitrary values into reserved fields unless hardware documentation explicitly requires a preserved or fixed value.
- Address-alignment invariant: many low-address macros shift by 2 or 5 and mask off low bits. Consumers must pass aligned GPU addresses or offsets before applying these fields.
- Hardware risk: wrong values in SDMA queue base, pointer, doorbell, VM, preemption, or reset fields can corrupt DMA scheduling, hang queues, mis-handle VM faults, or write to unintended memory.
- Synchronization risk: this shift/mask header must stay synchronized with the matching offset header and any generated register tables for GC 11.5.0. Correct masks with wrong offsets, or correct offsets with wrong masks, are both hardware programming bugs.
- Macro namespace risk: these macros are global after inclusion. Including incompatible ASIC-family register headers in the same translation unit can produce redefinitions or accidental use of the wrong generation's fields.

## Unresolved Cross-Chunk References

- The rest of `SDMA0_F32_CNTL` is after line 2579, including thread checksum clear/reset/enable fields, priority fields, and all masks for the register.
- The remainder of `gc_sdma0_sdma0hypdec` continues after this range, followed by additional SDMA0 performance and later address blocks in the same oversized header.
- The file-level include guard close and any later GC 11.5.0 register field groups are outside this chunk.
- Matching register offsets are not in this file; they must be resolved through `gc_11_5_0_offset.h`.
- Runtime sequencing rules for programming SDMA queues, halting F32, resetting virtual functions, invalidating UTCL1/TLBI state, and handling preemption are not present in this macro-only slice.
- Bit access type semantics, reset values, write-one-to-clear behavior, and reserved-field requirements are not encoded here and require the hardware register reference or generated metadata outside this chunk.


### chunk_f0fb226055ec_0002 lines 2580-5027

# Chunk Research: chunk_f0fb226055ec_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 2580-5027

## Scope

This chunk is a middle slice of the generated AMD GC 11.5.0 shift/mask header. It defines preprocessor constants for register bit positions and bit masks. The range starts in the tail of `SDMA0_F32_CNTL`, then covers SDMA0 performance registers, GRBM, CP, PA/GE/VGT/WD/IA, SQ/SQC/LDS/SP, SX/SPI, TD/TA, GDS, and ends in the middle of `DB_DEBUG`.

The content is data-only. It contains 2,173 `#define` lines: 1,092 `__SHIFT` macros and 1,081 `_MASK` macros across 244 visible register macro families. There are no functions, structs, enums, conditionals, loops, or runtime statements.

## APIs And Data Defined

The exported API surface is the set of register-field macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants with matching register offsets and AMDGPU register helper macros to pack, extract, poll, or decode hardware register fields.

Visible address blocks and main register families are:

- Boundary carry-in from `gc_sdma0_sdma0hypdec`: the remaining `SDMA0_F32_CNTL` thread control masks for F32 halt, reset, enable, checksum-clear, and thread priorities.
- `gc_sdma0_sdma0perfsdec`: SDMA0 performance-counter select/config/control registers, including counter 0/1 config, range select, mode, enable, clear, and global result control.
- `gc_sdma0_sdma0perfddec`: SDMA0 performance-counter low/high result fields and compare-value fields.
- `gc_sdma0_sdma0pwrdec`: `GFX_ICG_SDMA0_CTRL` clock soft-override bits for SDMA0 F32, performance counter, CE, dynamic, and register clocks.
- `gc_grbmdec`: GRBM control, status, power, read/write error, trap, interrupt, scratch, fence, invalid-pipe, UTCL2 invalidation range, and async VF violation fields.
- `gc_cpdec`: command processor debug/status/busy/stall fields for CPC, CPF, PFP, ME, MEC, CSF, queues, ROQ/STQ/MEQ thresholds and pointers, ring-buffer read/write pointers, command index/data, free counts, instruction pointers, and private-instruction/private-register interrupt debug bits.
- `gc_padec`: PA, GE, VGT, WD, IA, and graphics-pipe control/status fields for draw/DMA FIFO depths, UTCL1 control/status, QoS, shader-array/unit disable, rate controls, safe-register state, and primitive/geometry status.
- `gc_sqdec`: SQ/SQC/LDS/SP/SQG shader control and status fields, including mode/config flags, FIFO sizes, arbitration, host trap status, GL1H status, shader-rate config, interrupt message/mask fields, watchpoint address/control registers, indirect index/data, command fields, and miscellaneous SQC configuration.
- `gc_shsdec`: SX/SPI shader interface fields for debug, max wave IDs, graphics/CSG pipe control, EDC counts, PS CU enable, wavefront lifetime limits/status, load-balancer controls/data, WGP masks, export and scoreboard buffer sizes, active wave counts, trap-screen registers for pipes 0/1, and SPI crawler configuration.
- `gc_tpdec`: TD/TA texture pipe control, status, power, scratch, LOD/derivative/filter/cache/debug controls, and TA status counters.
- `gc_gdsdec`: GDS configuration, busy/status, enhancement, protection fault and VM protection fault decode fields, plus EDC counters for GDS, GRBM, OA, PHY, and pipe errors.
- Boundary carry-out into `gc_rbdec`: the first part of `DB_DEBUG`, with depth/stencil compression, fetch, HiZ/HiS, fast-Z/stencil, cull, viewport, z-plane, and cache/sync debug controls. Its masks continue after this chunk.

## Control Flow

There is no local runtime control flow. The only ordering is generated textual grouping by `// addressBlock:` comments and register-name comments.

The indirect consuming flow is:

1. GC 11.5.0 driver code includes `gc_11_5_0_offset.h` and this `gc_11_5_0_sh_mask.h` header.
2. Code reads or prepares a 32-bit register value using the matching `reg*` offset macro.
3. Field values are shifted by `__SHIFT` constants and masked with `_MASK` constants, usually through AMDGPU/SOC15 field helper macros or explicit bit operations.
4. The resulting value is written to hardware, or readback/status/error values are decoded and polled.

One direct include of this header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`. Many macros in this chunk are also part of the shared generated GC register ABI used by other ASIC-generation code patterns.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its macros are compile-time constants.

State affected by consumers includes:

- SDMA0 micro-engine and performance-monitor programming through F32 control, perf counter select/config, and result registers.
- GRBM global graphics state through idle/busy polling, power/clock controls, soft reset controls, traps, read/write error reporting, fences, scratch registers, and UTCL2 invalidation ranges.
- CP queue and pipeline diagnostics through CPC/CPF/PFP/ME/MEC status, busy, stall, ring, ROQ/STQ/MEQ, command, and instruction-pointer fields.
- Primitive assembly and geometry path state through PA/GE/VGT/WD/IA control/status and safe-register fields.
- Shader core behavior and diagnostics through SQ/SQC/LDS/SP/SQG/SPI/SX configuration, watchpoints, interrupts, trap screens, wave lifetime, active wave counts, load-balancer, and crawler fields.
- Texture pipe behavior and diagnostics through TD/TA control, power, status, scratch, and cache/filter/debug fields.
- GDS and ordered-append/error state through busy/status fields, protection-fault decode fields, VMID/address fault fields, and EDC counters.
- Depth-buffer debug behavior through the visible `DB_DEBUG` fields at the end of the chunk.

## Dependencies

- Matching register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`.
- Default/reset values, where generated for this ASIC generation, are expected in the matching `gc_11_5_0_default.h` header family if present.
- Field packing and extraction depend on AMDGPU register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32`, and `WREG32` in the wider driver.
- Hardware meaning depends on the GC 11.5.0 register database that generated this file; this header records bit locations but not behavioral prose, access permissions, reset semantics, or write-one-to-clear rules.
- The direct include user found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`; use of individual macros may be indirect through common helper patterns, token-pasting, or code shared with adjacent GC versions.

## Risks And Invariants

- Numeric shifts and masks are an ASIC contract. A one-bit drift can silently program or decode the wrong hardware field while still compiling.
- Macro names are API tokens. Register name, field name, double-underscore placement, and `_MASK`/`__SHIFT` suffixes must remain exact for direct references and token-pasting helpers.
- Shift/mask pairs must remain consistent: each mask should cover the bit range implied by its shift and field width. Manual edits risk creating mismatched pairs.
- Reserved and `UNUSED` fields appear throughout the chunk, especially in status, control, and fault registers. Consumers should preserve reserved bits according to hardware rules rather than assuming they are safe scratch bits.
- Several register families are repeated by index, instance, pipe, WGP, queue, or watchpoint, such as performance counter 0/1, scratch registers 0-7, SQ watch 0-3, SPI lifetime and active-count registers, and trap-screen pipe 0/1. Off-by-one edits can compile while targeting the wrong lane or queue.
- Busy/status/error/fault masks are often used in polling and diagnostics. Incorrect masks can cause false idle detection, missed fault reports, or misleading debug output.
- Some fields cover full 32-bit values, such as counter low/high, data, scratch, and pointer fields. Treating all macros as narrow bit flags would be wrong.
- `CP_INT_STAT_DEBUG` appears in this range without a preceding `//CP_INT_STAT_DEBUG` register comment, unlike most register families. Tools that derive inventory only from comment markers could miss those four macros.
- This chunk starts and ends on arbitrary line boundaries. Local completeness checks must account for partial `SDMA0_F32_CNTL` and `DB_DEBUG` definitions.

## Unresolved Cross-Chunk References

- `SDMA0_F32_CNTL` begins before line 2580. This chunk only contains the later shift and mask definitions for that register; the register comment and first field definition are in the previous chunk.
- `DB_DEBUG` continues after line 5027 with additional masks and following DB debug registers. This chunk contains all visible shifts for `DB_DEBUG` and only the first part of its masks.
- The header prologue, include guard, license, earlier SDMA0 queue and hypervisor register fields, and later RB/DB fields are outside this chunk.
- Address interpretation requires the matching offset header; this chunk does not provide MMIO addresses, base indices, register access types, or instance routing.
- Behavioral interpretation requires hardware documentation or consuming driver code. The names expose likely roles for status, busy, reset, fault, and debug fields, but exact side effects and access sequencing are not defined here.


### chunk_991ea751badf_0003 lines 5028-7372

# Chunk Research: chunk_991ea751badf_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 5028-7372

## Scope

This chunk is a middle slice of the generated GC 11.5.0 register shift/mask header. It is data-only C preprocessor content: it defines `__SHIFT` bit positions and `_MASK` bit masks for GPU graphics-core registers, with no functions, structs, enums, or executable statements.

The range begins inside the mask half of `DB_DEBUG`, continues through depth-buffer, render-backend, graphics-broadcast, color-buffer, GCEA arbitration, SPI throttling, and RMI register fields, then ends inside the `RMI_UTCL1_CNTL1` shift definitions. It contains 2,191 `#define` lines in the requested slice, including 1,096 visible shift definitions and 1,170 visible mask definitions; the mismatch is expected because the chunk starts and ends mid-register.

## APIs And Data Defined

The exposed API is a collection of preprocessor constants named in the generated form:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as a 32-bit hexadecimal constant with an `L` suffix.

Major visible register families are:

- Depth-buffer debug and flow-control fields: `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, `DB_DEBUG4`, `DB_DEBUG5`, `DB_DEBUG6`, `DB_DEBUG7`, stutter controls, credit limits, watermarks, subtile controls, cacheline/free FIFO depths, burst configuration, ring control, memory-arbiter watermarks, exception controls, and fine-grain clock-gating controls.
- Render-backend and global graphics fields: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, and `GB_GPU_ID`.
- Color-buffer controls: `CB_KEY_OVERRIDE_0` through `CB_KEY_OVERRIDE_7`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_CONTROL_4`, `CB_DCC_CONFIG`, `CB_DCC_CONFIG2`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_FGCG_SRAM_OVERRIDE`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS`.
- `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3` GCEA fields for DRAM and IO client-to-group maps, group-to-VC maps, lazy mode, CAM control, page/group burst behavior, read/write priority age, queuing, fixed priority, urgency, urgency masking, priority quanta, SDP arbitration, SDP priority, credits, tag/VCC/VCD reserves, request control, miscellaneous flags, latency sampling, MAM controls, EDC counters, GL2C XBR burst limits, probe control/map, error status, return-memory reserve, and SDP enable.
- `gc_spipdec2` SPI fields for `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`, covering PQ event timing, export throttle period/step/stall thresholds, skew count, enable, and reset.
- `gc_rmi_rmidec` RMI fields for general control, early write-ack and policy overrides, combined error/status flags, FIFO occupancy/free-space probes, crossbar configuration, probe-pop logic, UTC XNACK/permission controls, demux arbitration, and the visible beginning of UTCL1 control.

Several fields are multi-bit packed values rather than booleans, such as `GB_ADDR_CONFIG__PIPE_INTERLEAVE_SIZE`, `GB_ADDR_CONFIG__NUM_SHADER_ENGINES`, `DB_DEBUG2__CLK_OFF_DELAY`, `GCEA_*_PRI_*`, `GCEA_*_CLI2GRP_MAP*`, `GCEA_IO_*_URGENCY_MASKING`, `SPI_EXP_THROTTLE_CTRL__EXP_STALL_THRESHOLD`, `RMI_GENERAL_CNTL__VMID_BYPASS_ENABLE`, and `RMI_UTCL1_CNTL1__CLIENTID`.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly through consumers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, `IMU_RLC_RAM_GOLDEN_VALUE`, `RREG32_SOC15`, and `WREG32_SOC15` call sites.

Typical use is:

1. A GC 11.5.0 implementation includes `gc_11_5_0_offset.h` and this matching shift/mask header.
2. A symbolic register name and field name are passed to generated helper macros.
3. The helper token-pastes the register and field into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. Reads are masked and shifted into host values, or host values are shifted and masked before being written back to MMIO registers.

Because token pasting is the API contract, exact macro spelling is part of behavior. A field rename can break compilation; a numeric shift or mask error can compile cleanly while programming or decoding the wrong hardware bits.

## State And Data Effects

This header has no mutable state and performs no hardware access by itself. Its constants define how other code interprets or updates mutable GPU register state.

The state domains visible in this chunk include:

- DB depth/stencil debug, cache, FIFO, burst, exception, stutter, synchronization, and clock-gating state.
- RB/GB topology and addressing state, including backend disable/redundancy, backend mapping, GPU ID, pipe interleave, packer count, pipe count, shader engine count, render-backend-per-SE count, and compressed-fragment settings.
- CB behavior for DCC, key overrides, memory arbitration, cache eviction, and hardware-control workarounds.
- GCEA memory and IO arbitration state, including client routing, virtual-channel mapping, priority scheduling, urgency masking, reserve pools, credits, probe selection, EDC counters, latency sampling, and error reporting.
- SPI export throttling state.
- RMI routing, FIFO, crossbar, UTC/XNACK, demux, and UTCL1 invalidation/control state.

The masks and shifts must agree with the corresponding register offsets in `gc_11_5_0_offset.h`; this chunk only defines field layout, not register addresses.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` directly includes `gc/gc_11_5_0_sh_mask.h` together with `gc/gc_11_5_0_offset.h`.
- Register helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names generated here.
- SOC15 MMIO helpers and golden-setting macros combine this field header with register-address macros from `gc_11_5_0_offset.h`.
- Related AMDGPU graphics, GFXHUB, IMU/RLC, and SOC15 code uses the same field-name contract across ASIC variants for fields such as `GB_ADDR_CONFIG`, `DB_DEBUG2`, and `GCEA_MISC`.
- The authoritative register semantics come from AMD's generated ASIC register database; this header does not carry type, access-mode, reset-value, or side-effect metadata.

## Risks And Invariants

- The primary invariant is hardware-register fidelity. A one-bit shift or mask error can silently corrupt register programming or field decoding.
- Every complete field should normally have both a `__SHIFT` and `_MASK` macro. This chunk is not independently complete: it starts after the `DB_DEBUG` shift definitions and ends before the `RMI_UTCL1_CNTL1` mask definitions.
- Multi-bit masks must match their shifts and field widths. Examples in this chunk include topology fields in `GB_ADDR_CONFIG`, routing maps in `GCEA_*_CLI2GRP_MAP*`, urgency masks in `GCEA_IO_*_PRI_URGENCY_MASKING`, and client or VMID fields in RMI controls.
- Reserved fields such as `DB_DEBUG2__RESERVED1`, `RMI_GENERAL_STATUS__RESERVED_BIT_*`, and several spare/miscellaneous fields should not be treated as safe writable feature bits without external documentation.
- Debug, chicken, workaround, and clock-gating controls can alter hardware scheduling, cache coherency, stalls, power behavior, or error surfacing. Bulk changes are high risk even though the file is just macros.
- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` have parallel-looking fields. Consumers often read topology from these registers; mixing the writable and readback variants can produce wrong derived GPU topology.
- Repeated read/write pairs in GCEA, such as DRAM versus IO and RD versus WR controls, have similar names and masks. Copy/paste changes can compile while affecting the wrong traffic class.
- Address-block comments are documentation only; they do not scope macro names in C. Name uniqueness relies entirely on the generated register prefixes.

## Unresolved Cross-Chunk References

- Lines before 5028 contain the beginning of `DB_DEBUG`, including its field shift definitions and earlier masks. This chunk only sees the final `DB_DEBUG` masks.
- Lines after 7372 contain the remaining `RMI_UTCL1_CNTL1` shift definitions and all of its masks, followed by later RMI registers. The visible `RMI_UTCL1_CNTL1` data cannot be validated as a complete field set from this chunk alone.
- The matching address constants in `gc_11_5_0_offset.h` are outside this chunk, so absolute MMIO addresses and register instance information are unresolved here.
- Runtime programming paths for DB, CB, GCEA, SPI, and RMI registers are outside this header. This chunk identifies the field API they would consume, not when or why writes happen.
- Reset values, legal enumerations, write-one-clear behavior, privilege constraints, and hardware side effects are not represented in this generated mask header.


### chunk_d7c36ddeb620_0004 lines 7373-9768

# Chunk Research: chunk_d7c36ddeb620_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 7373-9768

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains preprocessor constants for graphics client, RMI/UTCL1, GCMC, GCVM L2, ATC L2, L2 TLB, VM context, and VM invalidation register fields.

The range is data-only C preprocessor content. It defines `*_SHIFT` bit positions and `*_MASK` bit masks for use with AMDGPU register field helpers. It has no structs, enums, functions, inline helpers, executable statements, or include directives. The chunk starts in the middle of `RMI_UTCL1_CNTL1` and ends in the middle of the `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*` series.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros describe bit layouts for 32-bit GC/MMIO registers. Consumers use them through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, and direct mask composition.
- Visible register families include:
- `RMI_*`: UTCL1 controls, RMI formatter controls, scoreboard control/status, crossbar and demux arbitration, clock control, GLX client-id maps, spare/override bits, and RMI redundancy repair controls.
- `GCR_PIO_*`: graphics cache request PIO control/data fields for data index, reset/done state, response tag, and readiness.
- `UTCL1_*`: UTCL1 bypass controls, forced invalidation bits, page-size fields, hash/bank/way selection, allocation logging, and UTCL1 busy/XNACK status.
- `GCMC_VM_*` and `GCMC_SHARED_*`: NB MMIO base/limit, PCI and TOM controls, framebuffer offset, aperture/default addresses, virtualization reset, active function id, VA 1TB VMID selection, no-allocate policy, FB/AGP/system aperture ranges, and L1 TLB control.
- `GCVM_L2_*` and `GCVML2_*`: L2 cache enable/fragment/cache-mode controls, L2 invalidate controls, L2 status/parity indicators, dummy-page fault registers, protection fault control/status/address/default-address fields, identity aperture fields, cache partition/bank selection, throttling, cache dump, credit-safety update bits, and GCR integration.
- `GC_ATC_L2_*`: ATC L2 translation request sizing, bank/cache update controls, cache data readout fields, fragment sizes, invalidation delay, ATS credit, status/parity info, clock/power control, and SDP port clock-enable fields.
- `GCL2TLB_*` and `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status and GPUVA/VMID translation-assist request/response fields for address, VMID/VFID, permissions, client id, request/ack, PTE attributes, NACK, and allocation hints.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: sixteen repeated VM context control field sets for context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `GCVM_CONTEXTS_DISABLE`: one disable bit per context 0-15.
- `GCVM_INVALIDATE_ENG0_*` through `GCVM_INVALIDATE_ENG17_*`: repeated semaphore, request, and acknowledgement field sets for 18 invalidation engines, plus the first address range low/high fields for engines 0-7 visible in this chunk.

Notable repeated layouts:

- `GCVM_CONTEXTn_CNTL` uses the same field layout for all contexts 0-15.
- `GCVM_INVALIDATE_ENGn_REQ` uses the same request layout for engines 0-17: `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, protection-fault clear, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENGn_ACK` uses the same acknowledgement layout for engines 0-17: `PER_VMID_INVALIDATE_ACK` plus `SEMAPHORE`.
- `GCVM_INVALIDATE_ENGn_ADDR_RANGE_LO32/HI32` uses the same address-range layout, but only engines 0-7 begin in this chunk and engine 7 is incomplete at the end boundary.

## Control Flow

There is no runtime control flow inside this header slice. Control flow is introduced by consumers that expand these macros while programming hardware registers.

The visible consumer for this ASIC is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`, which includes both `gc_11_5_0_offset.h` and this mask header. Its flow uses this chunk as follows:

- `gfxhub_v11_5_0_get_invalidate_req()` builds a `GCVM_INVALIDATE_ENG0_REQ` value by setting `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0/1/2`, `INVALIDATE_L1_PTES`, and `CLEAR_PROTECTION_FAULT_STATUS_ADDR`.
- `gfxhub_v11_5_0_print_l2_protection_fault_status()` decodes `GCVM_L2_PROTECTION_FAULT_STATUS` fields such as `CID`, `MORE_FAULTS`, `WALKER_ERROR`, `PERMISSION_FAULTS`, `MAPPING_ERROR`, and `RW`.
- GART enable initializes GCVM L2 cache state, enables `GCVM_CONTEXT0_CNTL`, disables identity aperture registers, configures contexts 1-15 through repeated offset writes, and programs all 18 invalidation-engine address ranges.
- VM hub initialization derives register spacing from offset macros outside this chunk but composes interrupt/fault masks from this chunk's `GCVM_CONTEXT1_CNTL__..._MASK` values.

These generated constants therefore affect runtime control indirectly: they decide which bits are set, cleared, or decoded when the graphics VM hub is initialized, invalidated, faulted, or disabled.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to manipulate GC hardware state in MMIO registers.
- Hardware state controlled through consumers includes VM context enablement, page-table depth and block size, retry/no-retry behavior, VM fault interrupt/default policy, GCVM L2 cache and invalidation policy, L1 TLB controls, aperture routing, page fault status capture, translation assist request/response data, and invalidation-engine request/ack/address-range state.
- `*_SHIFT` and `*_MASK` pairs must agree. Field helpers usually compute `(value << SHIFT) & MASK`; any mismatch can silently truncate values, shift them into adjacent fields, or make `REG_GET_FIELD` decode the wrong value.
- Repeated VM context and invalidation-engine layouts create implicit stride-based behavior in consumers. The mask layout must remain identical across context instances and engine instances when the offset header and driver code assume regular spacing.

## Dependencies

- Direct source consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk defines bit fields, while the offset header defines register addresses such as `regGCVM_CONTEXT0_CNTL`, `regGCVM_INVALIDATE_ENG0_REQ`, and `regGCVM_L2_PROTECTION_FAULT_STATUS`.
- Register helper dependency: AMDGPU macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `SOC15_REG_OFFSET`, and field-write helpers depend on the generated naming convention.
- VM hub integration: `struct amdgpu_vmhub` fields in the broader AMDGPU code store computed register offsets, context spacing, invalidation-engine spacing, fault masks, and VM hub callbacks that rely on these definitions.
- Hardware contract dependency: the authoritative GC 11.5.0 register database/generator is outside this chunk. The header should be treated as generated ABI-like data for this ASIC rather than handwritten logic.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can compile cleanly while programming the wrong hardware bits.
- Names are API. Token-pasting helpers require exact register and field names; renaming `GCVM_INVALIDATE_ENG0_REQ__INVALIDATE_L2_PTES_MASK` or changing field suffixes breaks consumers even if the numeric value is unchanged.
- Shift/mask consistency must be preserved for every field. Multi-bit masks such as `GCVM_L2_PROTECTION_FAULT_STATUS__CID_MASK`, `GCVM_CONTEXTn_CNTL__PAGE_TABLE_BLOCK_SIZE_MASK`, and `GCVM_INVALIDATE_ENGn_REQ__FLUSH_TYPE_MASK` are especially sensitive to off-by-one width errors.
- Repeated register blocks must remain layout-compatible. Driver loops assume context and invalidation-engine instances can be addressed by register spacing from the offset header while using one field layout from this mask header.
- VM fault behavior is high impact. Incorrect default/interrupt/crash/retry fields in `GCVM_L2_PROTECTION_FAULT_CNTL*` or `GCVM_CONTEXTn_CNTL` can change whether faults are retried, redirected, interrupted, or escalated.
- Invalidation request bits are high impact. Incorrect `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L1/L2 invalidate, or address-range masks can leave stale translations live or invalidate too broadly.
- Some fields are status-only or hardware-owned, such as busy, ready, fault, parity, ack, and semaphore bits. Consumers must not assume every macro is safe for arbitrary writes.
- The chunk is not a standalone header slice. It begins after the start of `RMI_UTCL1_CNTL1` and ends before the end of the address-range engine series.

## Unresolved Cross-Chunk References

- Lines before 7373 contain the include guard, earlier GC/RMI register families, and the first part of `RMI_UTCL1_CNTL1`; this chunk only contains the tail of that register's field definitions.
- Lines after 9768 contain the remainder of `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`, the corresponding high word, later invalidation-engine address-range fields, and the rest of the generated header.
- Offset definitions for all visible registers are outside this chunk in `gc_11_5_0_offset.h`; absolute MMIO addresses and register spacing cannot be validated from this chunk alone.
- Runtime behavior beyond the visible `gfxhub_v11_5_0.c` usage may be mediated by common AMDGPU VM hub helpers, SOC15 register helpers, interrupt handling, and KFD/VM code outside this header.
- The generated source database that explains reserved bits, hardware access type, reset values, and field enumerations is not present in this chunk.


### chunk_2d007f3ff424_0005 lines 9769-12378

# Chunk Research: chunk_2d007f3ff424_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 9769-12378

## Scope

This chunk is a generated AMD GPU register shift/mask header segment for the GC 11.5.0 register set. It does not define functions, structs, enums, or executable logic. Its exported API is a dense set of C preprocessor constants named in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, used by the AMDGPU driver to compose and decode MMIO register values.

The slice starts in the middle of the `GCVM_INVALIDATE_ENG7_ADDR_RANGE_HI32` definitions and ends in the middle of `CP_ECC_FIRSTOCCURRENCE_RING1`, so both boundaries require adjacent chunks for complete register coverage.

## APIs And Register Families

The visible macro API covers these register families:

- `GCVM_INVALIDATE_ENG7` through `GCVM_INVALIDATE_ENG17` address-range fields. The low 32-bit range registers expose `S_BIT` and `LOGI_PAGE_ADDR_RANGE_LO31`; high 32-bit registers expose `LOGI_PAGE_ADDR_RANGE_HI5`.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address fields. Base address halves use full 32-bit `PAGE_DIRECTORY_ENTRY` fields; start/end low halves use full 32-bit `LOGICAL_PAGE_NUMBER_LO32`; start/end high halves use a 4-bit `LOGICAL_PAGE_NUMBER_HI4`.
- Per-PF/VF PTE cache fragment sizing for global `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and per-context `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15`, with `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT` fields.
- GC VM, ATC L2, UTCL2, and GCL2TLB performance counter blocks. These include counter low/high result fields, select registers, mode registers, per-counter config registers, and result control registers.
- Shared VM/IOMMU controls: `GCVM_PCIE_ATS_CNTL`, `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`, `GCVM_IOMMU_CONTROL_REGISTER`, `GCVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, translation fault default page fields, and `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`.
- Shader program interface register masks under `gc_shdec`: pixel shader (`PS`), geometry/export shader (`GS`/`ESGS`/`ES`), hull/local shader (`HS`/`LSHS`/`LS`), and compute dispatch/program registers.
- Compute dispatch state: dispatch initiator flags, dimensions, start/restart coordinates, thread counts, program base, dispatch packet/scratch base, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, CU destination masks, static thread management for SE0-SE7, temp ring size, relaunch payloads, wave restore address, user data slots, dispatch tunnel/end, and reserved shader registers.
- Command processor registers under `gc_cppdec`: CU mask address/control, EOP queue wait, MGCG sync, CPC interrupt info/address/PASID, virtualization status, graphics error status, UTCL1 controls/errors, AQL status, ring buffer base/control/read/write pointer registers, privilege/interrupt controls, device/priority/fatal error registers, VMID registers, process quantum, doorbell ranges, per-ring interrupt controls/status, power clock halt controls, and first ECC occurrence fields.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated declaration order:

1. GCVM invalidation and context address macros finish the virtual-memory context map.
2. L2/PTE cache fragment and performance counter address blocks define instrumentation fields.
3. VM/IOMMU/translation-assist controls bridge into shader control registers.
4. Shader program resource fields define graphics and compute state programming layouts.
5. Command processor and ring-buffer fields define queue, interrupt, error, doorbell, and power-management register layouts.

Consumers supply these constants to bitfield helpers, shifts, masks, register programming macros, or direct MMIO read/modify/write code elsewhere. This header itself performs no masking operation, validation, or register access.

## State

The chunk represents hardware register state symbolically. Important state groups visible here include:

- GPUVM invalidation engine logical page address ranges and per-VMID/context page-table bounds.
- L2, ATC, UTCL2, and TLB performance counter selection, compare modes, enable/clear bits, and counter result registers.
- Translation policy state, including ATS enable, IOMMU enable, translation bypass/GPA-mode VMID masks, and default physical page behavior on translation faults.
- Shader pipeline state for resource allocation, program base addresses, user data SGPR payloads, request throttling, trap flags, checksum fields, CU enable masks, wave limits, LDS sizing, exception enables, WGP mode, memory ordering, and forward-progress controls.
- Compute dispatch state for grid dimensions, workgroup thread counts, packet/scratch addresses, CU scheduling/static thread management, relaunch/wave restore, user data, and dispatch completion.
- Command processor state for ring buffer configuration, read/write pointers, VMID binding, doorbell ranges, queue privileges, interrupts/status, UTCL1 error handling, fatal/error status, ECC first occurrence, and clock halt controls.

All state is external hardware state. The header only names bit positions and masks; it does not allocate storage.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- The include guard, file-level comments, generator provenance, and any shared helper macros are outside this line range.
- Register offset definitions are expected in sibling headers such as `gc_11_5_0_offset.h`; this chunk only supplies field shifts and masks.
- Downstream C code depends on the naming convention remaining stable so macros can pair with register offsets and AMDGPU helper APIs such as `REG_SET_FIELD`, `REG_GET_FIELD`, or explicit `FIELD_PREP`-style operations.
- Numeric constants use `L` suffixes and are intended as compile-time integer constants usable in preprocessor expressions, switch data, and register-value composition.
- The register names and field names are hardware ABI details; correctness depends on AMD's generated register database, not on local handwritten logic.

## Risks

- The chunk starts after the low half of `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`; merged research must recover that boundary from the previous chunk.
- The chunk ends before `CP_ECC_FIRSTOCCURRENCE_RING1__OBSOLETE_MASK`, so this report has an incomplete final register definition.
- Many repeated per-context, per-counter, per-shader-stage, and per-ring definitions differ only in small field names or masks. Manual edits or searches are prone to off-by-one context/ring mistakes.
- Field widths vary by register even when names look similar. For example, some high address halves are 4, 5, 8, 16, or 32 bits depending on the register family.
- Some registers expose broad `0xFFFFFFFFL` data fields while adjacent controls expose sparse high-bit flags. Treating all macros as full-width payloads would corrupt reserved bits.
- Interrupt enable/status masks for general `CP_INT_CNTL`/`CP_INT_STATUS` and per-ring variants have overlapping but non-identical field sets; code should not assume ring0, ring1, and global interrupt layouts are interchangeable.
- Several fields are labeled reserved or obsolete. They remain exported as masks, but consumers should avoid assigning behavioral meaning without checking the hardware documentation and adjacent driver usage.
- Because this is generated hardware ABI data, regenerating from a different register source can create broad textual churn with behavioral impact despite no C control-flow changes.

## Unresolved Cross-Chunk References

- Previous chunk: completes earlier GCVM invalidation engines and contains the missing low-half definition for `GCVM_INVALIDATE_ENG7_ADDR_RANGE_LO32`.
- Next chunk: completes `CP_ECC_FIRSTOCCURRENCE_RING1` and continues into subsequent GC/CP register families.
- Whole-file context is needed to identify the include guard, generation source, and full address-block order.
- Offset/header pairing is outside this chunk; a merged per-file report should connect these shift/mask macros to the corresponding register offset definitions in sibling generated headers.
- Actual AMDGPU call sites that program these fields are not visible here and must be researched in driver source files that include this header.


### chunk_adcafce1767a_0006 lines 12379-14864

# Chunk Research: chunk_adcafce1767a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 12379-14864

## Scope

This chunk is a generated AMD GC 11.5.0 register mask/shift header slice. It contains preprocessor constants only; there are no C functions, structs, storage definitions, or local executable paths. The visible API is the set of `#define` names used by AMDGPU register helpers to pack or extract bit fields from CP, CPC, MEC, SPI, HPD/HQD, TCP, and GDS registers.

The range begins with the tail of the earlier CP ECC area: `CP_ECC_FIRSTOCCURRENCE_RING1__OBSOLETE_MASK` is visible at the first line while its paired shift and comment are immediately before the chunk. It ends inside the `GDS_OA_VMID4` register block, after the `MASK__SHIFT` and `UNUSED__SHIFT` defines but before that block's mask defines, which continue in the next chunk.

## APIs And Data Defined

- Defines 2,159 macros: 1,080 `__SHIFT` macros and 1,079 `_MASK` macros. The one-count imbalance is caused by the chunk boundary splitting `GDS_OA_VMID4`.
- Uses 319 generated comment headers, mostly register names plus address block markers for `gc_spipdec`, `gc_cpphqddec`, `gc_tcpdec`, and `gc_gdspdec`.
- Provides CP/CPC debug, queue polling, interrupt enable/status, priority, context, VMID reset/preempt/status, suspend/resume, DDID, queue status, ring-buffer, DMA watchpoint, doorbell, timestamp, SDMA, UTCL1, soft-reset, and busy-hysteresis field macros.
- Provides repeated `CP_ME1_PIPE[0-3]` and `CP_ME2_PIPE[0-3]` interrupt control/status masks for query, dequeue, ECC, SUA, GPF, WRM timeout, privileged register, opcode, timestamp, reserved-bit, and generic interrupt bits.
- Provides MEC interrupt-disable masks for `CP_MEC1_F32_INT_DIS` and `CP_MEC2_F32_INT_DIS`, covering EDC, privilege, reserved-bit, wave restore, SUA, IQ timer, GPF, queue-message, and fatal EDC interrupt sources.
- Defines graphics queue/HQD register fields under `CP_GFX_*`, including MQD base/control, HQD active/VMID/priority/quantum/base/rptr/wptr/dequeue/mapped/queue manager/IQ timer/HQ status/control, graphics HPD status/control, OSPRE fence addresses/data, and `CP_HQD_GFX_*`.
- Defines compute HPD/HQD fields in `gc_cpphqddec`, including UTCL1 error reporting, MQD base/control, HQD active/VMID/persistent state, pipe and queue priority, quantum, PQ/IB/EOP base and pointer registers, doorbell control, queue control, dequeue/offload/semaphore/message/atomic controls, HQ scheduler/status/control words, context-save/suspend state, GDS resource state, AQL control, DDID counters, and dequeue status.
- Defines SPI arbitration and scheduling controls in `gc_spipdec`, including `SPI_ARB_PRIORITY`, arbitration cycles, WCL pipe percentages for GFX/HP3D/CS0-CS7, user accumulation VMID control, graphics debug per-VMID control, queue reset, and wavefront context save.
- Defines TCP watchpoint registers in `gc_tcpdec` for watch slots 0-3, each with high/low address and control fields.
- Defines GDS VMID allocation fields in `gc_gdspdec`: `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE`, `GDS_GWS_VMID0` through `GDS_GWS_VMID15`, and the start of `GDS_OA_VMID0` through `GDS_OA_VMID4`.

## Control Flow

There is no direct control flow. At runtime, other AMDGPU/KFD/MES code includes this generated header and uses these constants with register access helpers such as read-modify-write field setters, raw MMIO reads/writes, and SOC15 register offset macros.

The implicit hardware programming flow is:

- Driver code selects GC 11.5.0 register offsets and masks for the detected ASIC.
- Queue setup code programs MQD/HQD/PQ/IB/EOP base addresses, priorities, quantum, VMID, doorbells, scheduler state, and active bits.
- Interrupt and error handling paths enable or inspect CP/CPC/MEC/HQD interrupt, EDC, GPF, SUA, opcode, UTCL1, and dequeue status bits.
- Suspend, preemption, context-save, and restore paths use the CP/CPC/HQD suspend and context-save fields.
- Debug or diagnostic paths program DMA/TCP watchpoints, SPI debug/per-VMID settings, timestamps, busy hysteresis, and queue/HQD status reads.
- GDS allocation paths use VMID base/size, GWS, and OA masks to partition global data share resources across VMIDs.

## State And Data Effects

- The chunk declares no C state and has no side effects by itself.
- The constants indirectly affect MMIO hardware state when used by consumers. A wrong shift or mask can silently target the wrong bit field while still compiling.
- Several fields represent enable/status pairs or state-machine controls: interrupt enable/status bits, dequeue request/status bits, HQD active/mapped/idle bits, doorbell hit/enable bits, suspend/resume bits, EOP fetcher control, and UTCL1 error reporting.
- Address fields are split across low/high registers with alignment encoded by shifts and masks, for example MQD, PQ, IB, EOP, context-save, DDID, DMA watch, TCP watch, and fence address fields. Consumers must pair low and high halves from the same logical register family.
- Repeated instance families are part of the API contract. `CP_ME1_PIPE0_INT_CNTL` through `CP_ME2_PIPE3_INT_STATUS`, watch slots 0-3, VMIDs 0-15, and CS pipe percentages 0-7 have parallel layouts but distinct target registers.
- Full-width `0xFFFFFFFFL` masks are common for control, status, pointer, scheduler, and data registers; callers must avoid signed-width assumptions when composing or testing these values.

## Dependencies

- Depends on companion GC 11.5.0 offset/default headers for the actual register addresses and reset defaults. This file only defines bit positions and masks.
- Depends on AMDGPU register helper macros and SOC15/KFD/MES code that consume the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Depends on hardware register metadata used to generate the file; legal enum values, access modes, write-one-clear semantics, and reset behavior are not described in this chunk.
- Cross-file consumers visible elsewhere in the AMDGPU tree include KFD and MES queue-management code that reads/writes `regCP_HQD_ACTIVE` and uses `CP_HQD_ACTIVE__ACTIVE_MASK` or `REG_SET_FIELD(..., CP_HQD_ACTIVE, ACTIVE, ...)`.
- Comparable older GC headers show many of the same CP/HQD/GDS macro families, but GC 11.5.0 field layouts should be treated as ASIC-specific and not inferred from earlier generations without checking the matching generated file.

## Risks And Invariants

- Manual edits are high risk because this is generated hardware ABI data. A typo in a mask, shift, or register prefix can produce valid C that misprograms GPU queues or error handling.
- Each complete field should have both a `__SHIFT` and `_MASK` macro. The visible imbalance is a chunk artifact at `GDS_OA_VMID4`, not necessarily a source-file defect.
- Control/status fields with names such as `ACTIVE`, `MAPPED`, `DEQUEUE`, `SUSPEND`, `RESUME`, `PREEMPT`, `HALT_FETCHER`, `INT_ENABLE`, `INT_STATUS`, `ERROR`, `BUSY`, `IDLE`, and `DOORBELL` are behaviorally sensitive and may affect running queues.
- Queue base, pointer, and report-address masks encode alignment requirements. Using unshifted byte addresses or mixing low/high halves can corrupt queue fetch, read-pointer reporting, EOP handling, or context-save state.
- VMID and GDS resource fields affect isolation and resource ownership. Incorrect masks around `VMID`, `GWS_SIZE`, `GWS_PNTR`, `OA_REQUIRED`, `OA_ACQUIRED`, and GDS per-VMID base/size could cross VMID boundaries.
- Repeated generated blocks must remain internally synchronized unless the hardware database intentionally differs. Copying a field from ME1 to ME2, watch slot 0 to slot 3, or VMID0 to VMID15 without checking names can target the wrong register.

## Unresolved Cross-Chunk References

- Lines before 12379 contain the start of `CP_ECC_FIRSTOCCURRENCE_RING1`; this chunk only includes its trailing `OBSOLETE_MASK`.
- Lines after 14864 contain the rest of `GDS_OA_VMID4` and later GDS OA VMID definitions, so this chunk alone cannot prove that the `GDS_OA_VMID4` shift macros have matching masks.
- Companion offset and default macros for all registers named here are outside this chunk.
- Driver code that sequences queue setup, interrupt handling, context save/restore, GDS allocation, and watchpoint programming is outside this generated header.
- Legal values for scheduler type, dequeue request/status, interrupt type, cache policy, quantum scale/duration, doorbell mode/source, offload modes, SPI arbitration values, and GDS resource encodings are not defined here.


### chunk_37dfdb6472ce_0007 lines 14865-17378

# Chunk Research: chunk_37dfdb6472ce_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 14865-17378

## Scope

This chunk is a generated AMD GC 11.5.0 shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, storage definitions, runtime branches, or direct register accesses in this range.

The chunk starts inside the `GDS_OA_VMID4` register, containing only its two mask definitions, then covers the rest of the GDS OA VMID mask series, GDS/GWS reset and context-switch fields, a `gc_rasdec` signature block, and a large `gc_gfxdec0` context-register block. It ends inside `SPI_PS_INPUT_CNTL_30`, after only its first three shift constants.

## APIs And Register Macro Surface

The exported API is the macro namespace consumed by AMDGPU register helpers and generated register programming tables:

- `REGISTER__FIELD__SHIFT` defines the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` defines the pre-shifted bit mask for that field.
- `// addressBlock:` comments group generated hardware blocks but do not compile into symbols.

Major macro groups in this chunk:

- Lines 14865-14921: tail of `GDS_OA_VMID4` plus complete `GDS_OA_VMID5` through `GDS_OA_VMID15`, each exposing a 16-bit OA mask field and upper unused bits.
- Lines 14922-15185: GDS/GWS control and status fields, including `GDS_GWS_RESET0` resource reset bits 0-31, `GDS_GWS_RESET1` resource reset bits 32-63, indexed `GDS_GWS_RESOURCE_RESET` reset/resource-id fields, compute max wave id, OA reset masks/reset trigger fields, CS/GFX context-switch status/counters, PS/GS context-switch counters, and `GDS_MEMORY_CLEAN` start/finish fields.
- Lines 15188-15251: `gc_rasdec` RAS signature controls and 32-bit signature fields for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- Lines 15254-15577: depth-buffer and memory-surface fields: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, depth view, render override controls, HTILE/depth/stencil base and size registers, depth bounds/clear values, `DB_Z_INFO`, `DB_STENCIL_INFO`, reserved DB registers, VRS center locations, high address parts, and `DB_RMI_L2_CACHE_CONTROL`.
- Lines 15578-15601: texture/buffer/coherency destination base-address fields, including `TA_BC_BASE_ADDR`, high address parts, and `COHER_DEST_BASE*`.
- Lines 15602-16073: PA/SC rasterization viewport and scissor fields: window offset/scissor, cliprects, edge rules, hardware screen offsets, target and shader masks, generic scissor, 16 viewport scissor rectangles, 16 viewport Z min/max pairs, raster config, screen extent, and tile steering override.
- Lines 16074-16167: context metadata and VRS/cache controls, including `CP_PERFMON_CNTX_CNTL`, pipe/ring/VMID, context reserved registers, VRS override, VRS feedback/rate base and size, VRS rate cache policy controls, multi-primitive index reset, and `CB_RMI_GL2_CACHE_CONTROL`.
- Lines 16168-16236: color/depth blend and stencil controls, including RGBA blend constants, `CB_FDCC_CONTROL`, coverage output, `DB_STENCIL_CONTROL`, and front/back stencil ref/read/write masks.
- Lines 16237-16596: 16 full viewport transform groups (`PA_CL_VPORT_{X,Y,Z}{SCALE,OFFSET}` for viewports 0-15), six user clip planes (`PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`), program near clip Z, and `PA_RATE_CNTL`.
- Lines 16605-17378: pixel shader input control registers. `SPI_PS_INPUT_CNTL_0` through `_19` include `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`; `_20` through `_29` omit those fields and use a shorter repeated layout. `_30` starts at line 17375 but this chunk includes only `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shifts.

Representative field layouts:

- `DB_RENDER_CONTROL`: clear/copy/resummarize/decompress enables, compression disable bits, copy sample/centroid, pixel-shader invoke disable, OREO/export-order controls, and max tiles per wave.
- `DB_RENDER_OVERRIDE` and `DB_RENDER_OVERRIDE2`: forced HiZ/HiS behavior, fast Z/stencil disable controls, read/dirty/valid forcing, z-range/stencil result preservation, hierarchical-kill controls, z/stencil function overrides, and partial-squad controls.
- `DB_Z_INFO` and `DB_STENCIL_INFO`: format, sample count or stencil format, swizzle mode, fault behavior, residency/iterate flags, expclear support, read size, tile enable/disable, and Z range precision.
- `PA_SC_RASTER_CONFIG`: RB, PKR, SC, and SE map/select fields used by raster backend mapping.
- `SPI_PS_INPUT_CNTL_*`: PS interpolator attribute offset/default/flat-shade/primitive-attribute/duplication/FP16/default-valid controls, with early slots also carrying point-sprite texture fields.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

1. Driver code includes this generated header along with the matching GC 11.5.0 register offset header.
2. Register helper macros or packet-building code combine offset symbols with these shift/mask constants.
3. Hardware-facing code performs read/modify/write, direct writes, field extraction, or polling using the resulting values.

The macro order follows generated hardware-register order. Repeated arrays such as GDS VMID masks, GWS reset bits, viewport scissors, viewport transforms, viewport Z ranges, clip planes, and PS input controls are declarative register layouts; loop structure and sequencing are not present here.

## State Model

The chunk describes hardware-visible state fields rather than software-owned state.

GDS state includes ordered-append VMID masks, GWS resource reset bits, compute maximum wave ID, OA pipeline reset masks, context-switch read/write counters and statuses, and a memory clean start/finish handshake. These fields are likely touched by command processor, queue setup, reset, and context-switch paths outside this header.

RAS state is represented as an enable bit, an input bus mask, and raw 32-bit signatures for several graphics subblocks. The header does not define how signatures are sampled, compared, cleared, or reported.

DB/CB state covers depth/stencil/color render control, compression and expclear behavior, z/stencil surface layout and base addresses, cache policies, blend constants, coverage output, stencil operations, and stencil reference/mask values. These are context registers programmed by graphics command streams or driver setup paths.

PA/SC/CL state covers screen/window/generic/viewport scissors, cliprect rules, edge rules, viewport Z bounds, raster backend mapping, tile steering, VRS override and VRS rate image/cache state, viewport scale/offset transforms, user clip planes, and near-clip/rate controls.

Context metadata state includes CP perfmon context control, pipe/ring/VMID selection fields, and reserved context registers. The field names expose the storage layout but not ownership or scheduling rules.

SPI PS input state maps pixel shader input attribute slots to offsets and interpolation/default behavior. Slots 0-19 have point-sprite texture fields visible in this chunk; slots 20-29 do not. Slot 30 is incomplete at this chunk boundary.

## Dependencies

This fragment has no local include directives or code dependencies inside the line range. Its practical dependencies are external:

- The surrounding `gc_11_5_0_sh_mask.h` include guard and the earlier/later macro definitions in the same generated file.
- The matching GC 11.5.0 register offset/address header, which provides the actual `reg...` or `mm...` register addresses paired with these field names.
- AMDGPU register helper macros such as field-setting/extraction helpers that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Hardware register metadata or specifications for reset values, access types, side effects, enum meanings, and write ordering. This shift/mask file encodes bit layout only.
- Runtime AMDGPU GC/GFX, CP, RAS, and graphics pipeline code that decides when these context and status fields are programmed, read, or polled.

The repository search shows `gc_11_5_0_sh_mask.h` included by `gfxhub_v11_5_0.c`, and older-generation files contain similarly named fields used by GFX setup code. Direct consumers for this exact slice are not visible in the chunk itself.

## Risks And Fragility

- Boundary incompleteness: line 14865 starts after the `GDS_OA_VMID4` shifts, so this chunk only contains the `GDS_OA_VMID4` masks. Lines after 17378 contain the rest of `SPI_PS_INPUT_CNTL_30`.
- These are generated hardware constants. A wrong mask or shift compiles cleanly but can silently target the wrong field, corrupt adjacent fields, or break a hardware sequence.
- Many fields have access semantics that the names only hint at. `*_RESET`, `*_START`, `*_FINISH`, `*_STATUS`, `*_CLEAN`, and context-switch counter fields may require write-one-to-clear, polling, ordering, or privilege rules not represented here.
- `*_MASK_MASK` names are valid for fields whose hardware field is named `MASK`; scripts must distinguish the field name from the generated `_MASK` suffix.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and full-width `0xFFFFFFFFL`; consumers should use existing AMD helper patterns to avoid signedness or width issues.
- Repeated numbered groups are easy to mis-index. Examples include GWS resources 0-63, VMIDs 4-15 in this chunk, viewport scissors and transforms 0-15, clip planes 0-5, and PS input controls 0-30.
- The PS input-control layout changes after slot 19 in this chunk: slots 0-19 include point-sprite fields while slots 20-29 do not. Code generation or validation that assumes one uniform schema for all slots can be wrong.
- Cache-policy and compression-control fields in DB/CB/VRS blocks can affect correctness and performance; this header does not document valid combinations.

## Unresolved Cross-Chunk References

- Lines before 14865 contain the beginning of the GDS OA VMID series, including `GDS_OA_VMID0` through `GDS_OA_VMID4` shifts and earlier masks.
- Lines before 14865 also contain the address-block context for the GDS block; this chunk starts after that block has already been introduced.
- Lines after 17378 contain the remaining shifts and masks for `SPI_PS_INPUT_CNTL_30` and likely subsequent PS input-control registers or later SPI/graphics context fields.
- Register offsets, base indices, reset values, access permissions, field enum values, and side-effect semantics are outside this `*_sh_mask.h` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU implementation code.
- Runtime call paths that program these fields are not present here. Sequencing and synchronization described in this report are inferred from field names and AMD generated-register conventions, not from code in the chunk.


### chunk_b3dbd845f8f5_0008 lines 17379-19745

# Chunk Research: chunk_b3dbd845f8f5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 17379-19745

## Scope

This chunk is a generated AMD GC 11.5.0 register shift/mask header slice. It contains only preprocessor constants grouped by register-name comments. There are no functions, structs, enums, local includes, conditionals, or executable statements in this range.

The chunk starts mid-register in `SPI_PS_INPUT_CNTL_30`, after several shift definitions from that register have already appeared in the previous chunk. It then covers shader processor interpolation/export controls, shader export formats, SX downconvert/blend optimization controls, CB blend controls, VGT draw/index/event controls, PA clip/setup/scan-converter state, DB depth/stencil/HTILE/EQAA/shader state, tessellation/NGG state, sample-location and AA-mask state, binner/conservative rasterization controls, and color-buffer target definitions through the beginning of `CB_COLOR7_INFO`. It ends mid-register after the `CB_COLOR7_INFO__LINEAR_GENERAL__SHIFT` definition, before the rest of that register's shifts and masks.

## APIs And Exports

The exported API is a set of C preprocessor macros consumed by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives a bitfield shift.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

Major register families in this chunk include:

- `SPI_*`: pixel-shader input control continuation for `SPI_PS_INPUT_CNTL_30` and full `SPI_PS_INPUT_CNTL_31`, vertex/pixel shader export and input masks, interpolation controls, barycentric controls, scratch base registers, temporary ring sizing, and shader export format registers.
- `SX_*`: MRT format mapping disable, pixel-shader downconvert selection, blend optimization epsilon/control fields, and per-MRT blend optimizer fields `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- `CB_BLEND*` and `CB_COLOR*`: per-render-target blend state for MRT 0-7, color control, and render-target base/view/info/attribute/FDCC/DCC base fields for color targets 0-6 plus the beginning of target 7.
- `VGT_*`, `GE_*`, `IA_*`, and `WD_*`: DMA base/size/index type, draw initiator and payload controls, events, primitive ID state, streamout opaque draw state, GS/tessellation/NGG subgroup configuration, shader-stage enablement, and generic enhance registers.
- `DB_*`: depth control, EQAA, shader control, HTILE surface, stencil-results compare state, preload region, and alpha-to-mask controls.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*`: clip, viewport transform, VS output, NaN/Inf handling, line/point/polygon setup, primitive filtering, VRS, stereo, scan-converter mode, centroid priority, AA sample locations, AA masks, shader control, binner controls, NGG scan-converter limits, and conservative rasterization.

Several groups are mechanically repeated over hardware instances: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` for the four 2x2 pixel positions and 16 sample slots, and `CB_COLOR0_*` through `CB_COLOR6_*` with a partial `CB_COLOR7_*` sequence.

## Control Flow

There is no runtime control flow. The declarative ordering follows the generated register layout:

- A comment names each register.
- Shift macros usually appear first for each register, followed by matching mask macros.
- Repeated hardware slots use identical field layouts with numbered register prefixes.
- Full-width data/base registers collapse to a single `DATA_REGISTER`, `BASE_256B`, `OFFSET`, `SIZE`, `VALUE`, or similar field with `SHIFT 0x0` and `MASK 0xFFFFFFFFL`.

Runtime behavior is external. Driver code that includes this header combines these constants with register offsets and MMIO helper macros/functions to pack fields, write registers, decode reads, or set/clear bits.

## State Model

The macros describe hardware state rather than software-owned state. Visible state includes:

- Shader input interpolation and export state: SPI pixel input enables/addresses, VS export count, interpolation and barycentric controls, shader scratch address high/low, shader index/position/Z/color export format fields, and PS input interpolation counts.
- Render output and blending state: SX downconversion and blend optimizer programming, CB blend equations and blend factors, CB color global mode/ROP controls, and per-target color base/view/info/attribute/FDCC/DCC state.
- Primitive assembly and geometry state: VGT DMA source/index controls, draw initiation, primitive ID reset/enable, event generation, streamout opaque draw values, tessellation distribution/function parameters, LS/HS configuration, GS instance/max output state, NGG subgroup and shader-stage enables.
- Rasterization and clipping state: PA clip planes and clip-space controls, viewport transform enables, point/line/polygon setup, culling and polygon offset, VRS combiners, stereo routing, primitive filtering, sample positions, AA masks, centroid priorities, conservative rasterization, binner configuration, and scan-converter mode.
- Depth/stencil and multisampling state: DB depth comparison/write/stencil controls, EQAA sample/count settings, shader depth/export behavior, HTILE surface layout bits, stencil-result compare state, preload rectangle, alpha-to-mask offsets, and AA configuration fields.

Most fields are single-register packed bitfields. Masks define width and placement; shifts define the corresponding value alignment. Some fields occupy high bits such as `0x80000000L`, and repeated sample-location fields pack 4-bit X/Y nibbles for samples across the 32-bit word.

## Dependencies

Direct dependencies are limited to C preprocessor inclusion:

- Consumers must include this generated header before referencing the macro names.
- Consumers need companion GC 11.5.0 register offset/address headers; this file provides field shifts and masks only.
- Consumers depend on AMDGPU register access helpers that correctly apply masks and shifts when constructing MMIO values.
- Correctness depends on the ASIC register specification or generator that produced `gc_11_5_0_sh_mask.h`; this chunk does not encode reset values, access permissions, legal enum values, or sequencing rules.

There are no local type dependencies and no dependencies on functions defined elsewhere in this chunk.

## Risks And Fragility

- Boundary incompleteness: the range starts inside `SPI_PS_INPUT_CNTL_30`, so the first visible definitions are not a complete register. The range ends inside `CB_COLOR7_INFO`, leaving that register incomplete.
- Mask/shift coupling: every consumer assumes each `__SHIFT` matches its corresponding `_MASK`. A generator error or manual edit can silently corrupt adjacent hardware fields.
- Repeated-instance drift: repeated MRT, CB color target, and AA sample-location blocks look nearly identical. A single instance-specific typo can be hard to detect by inspection.
- Signedness and width: masks use `L` suffix constants, including `0xFFFFFFFFL` and high-bit masks. Consumers should treat these as unsigned register bit patterns to avoid signed-long surprises in expressions.
- Hardware access semantics are absent: fields may be read-only, write-one-to-clear, latched, timing-sensitive, or dependent on command-stream ordering. The header does not identify those semantics.
- Reserved fields are exposed in some registers, especially `DB_HTILE_SURFACE`; writing reserved masks without external policy can be unsafe.
- Cross-register consistency is external: for example, CB color target base/view/info/FDCC/DCC fields must match surface layout/compression state maintained elsewhere, and PA/DB/SPI sample and interpolation controls must agree with shader and pipeline state.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `SPI_PS_INPUT_CNTL_30` is outside this range, including `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shift definitions visible just before line 17379.
- Previous chunk: `SPI_PS_INPUT_CNTL_0` through at least `SPI_PS_INPUT_CNTL_29` likely define the earlier pixel-shader input slots that establish the repeated layout continued here.
- Next chunk: `CB_COLOR7_INFO` is incomplete; only `FORMAT__SHIFT` and `LINEAR_GENERAL__SHIFT` are present in this range. The remaining `CB_COLOR7_INFO` shifts and all masks are expected after line 19745.
- Next chunk: subsequent `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR7_DCC_BASE`, and any later color/depth-buffer registers are outside this range.
- Whole-file context: include guards, generated-file provenance, register address definitions, enum value meanings, reset values, and access policy metadata are outside this `sh_mask` chunk.


### chunk_87d98eb51d28_0009 lines 19746-22229

# Chunk Research: chunk_87d98eb51d28_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 19746-22229

## Scope

This chunk is a generated AMD GC 11.5.0 register field mask header section. It contains preprocessor constants only: register field `__SHIFT` values and `_MASK` bitmasks, grouped by register comments and address-block comments. There are no functions, structs, executable statements, or runtime branches in this slice.

The chunk spans 2,484 lines with 2,161 `#define` entries: 1,082 shift definitions, 1,093 mask definitions, and register/address-block comments. It begins inside the `CB_COLOR7_INFO` field list and ends inside the `SPI_RESOURCE_RESERVE_CU_3` field list, so both ends depend on adjacent chunks for complete register-series context.

## Macro API

The public API is the generated macro naming contract consumed by AMDGPU register helpers:

- Field shifts use `REGISTER__FIELD__SHIFT`.
- Field masks use `REGISTER__FIELD_MASK`.
- Register names correspond to `regREGISTER` address macros in sibling offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`.
- C code can combine these constants with AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_FIELD15_PREREG`.

Visible register groups include:

- Color buffer target 7 and shared color-buffer series fields: tail of `CB_COLOR7_INFO`, `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR7_DCC_BASE`, `CB_COLOR[0-7]_BASE_EXT`, `CB_COLOR[0-7]_DCC_BASE_EXT`, `CB_COLOR[0-7]_ATTRIB2`, and `CB_COLOR[0-7]_ATTRIB3`.
- PF/VF command processor and GRBM controls: `CONFIG_RESERVED_REG0/1`, `CP_MEC_CNTL`, `CP_ME_CNTL`, `GRBM_GFX_CNTL`, and `GRBM_NOWHERE`.
- PF/VF primitive assembly and scan converter controls: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE*`, binning controls/events/perf counters, FIFO sizing, trap-screen locks, `PA_PH_ENHANCE`, and light-shaft/binner timeout registers.
- PF/VF shader queue controls: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, and shader TBA/TMA address halves.
- PF-only control/debug blocks: `CP_FETCHER_SOURCE`, CP HPD ROQ/status fields, DIDT EDC controls/status/thresholds/stall patterns, SPI debug/arb/resource-limit fields, TCP invalidate/status/control fields, GDS controls, UTCL1 controls, and PMM/GCR controls.
- Power, current, and activity accounting registers under `gc_pfonly_gccacdec`: `GC_CAC_*`, `SE_CAC_*`, `GC_EDC_*`, throttle controls/status, stall-pattern controls, performance counters, indirect index/data registers, and many 16-bit CAC weight-pair registers.
- Start of `gc_pfonly2_spidec`: `SPI_RESOURCE_RESERVE_CU_0` through the shift definitions for `SPI_RESOURCE_RESERVE_CU_3`.

## Control Flow

This header has no local control flow. Runtime behavior is created only when driver code includes the header and uses the macros to compose or decode register values.

The practical flow in consumers is:

1. Select a `reg*` address from `gc_11_5_0_offset.h`.
2. Read or initialize a 32-bit register value.
3. Use this header's mask and shift macros, often through `REG_SET_FIELD` or `REG_GET_FIELD`, to isolate or set named hardware fields.
4. Write the result through SOC15 AMDGPU register accessors.

The chunk's address-block comments also encode access-domain expectations. Blocks labelled `gc_pfvf_*` are visible in PF/VF contexts, while `gc_pfonly_*` and `gc_pfonly2_*` indicate fields intended for physical-function-only programming paths.

## State

The file itself carries no mutable state, but the macros describe stateful hardware registers:

- Color-buffer state: render-target base/DCC base extensions, mip dimensions, depth/resource type, swizzle mode, FDCC/DCC compression controls, blend optimization flags, and per-target attributes.
- Command processor state: MEC/ME/PFP/CE pipe resets, halts, steps, pipe disables, and instruction-cache invalidation bits.
- Rasterization/binning state: VRS surface behavior, scan-converter enhancements, binning event enables, FIFO sizes, wave/table controls, trap-screen locks, and timeout/perf controls.
- Shader/debug state: SQ runtime/debug flags, shader trap memory address halves, SPI wave/debug/trap controls, shader resource limits, and compute wavefront context-save status.
- Cache/memory-system state: TCP invalidation and status/control bits, UTCL1 controls, GCR target disables, credit-safe bits, and GDS restore/enhancement fields.
- Power/throttle/accounting state: DIDT/EDC thresholds, hysteresis, throttle steps, stall patterns, PCC/PWRBRK counters, CAC aggregate windows, indirect CAC accessors, and many per-unit CAC weight fields.
- CU resource reservation state: `SPI_RESOURCE_RESERVE_CU_*` fields reserve VGPR, SGPR, LDS, waves, and barriers per compute-unit index.

Most values are 32-bit masks. Many CAC weight registers pack two 16-bit signal weights at shifts `0x0` and `0x10`; several aggregate, indirect-data, base-address, and counter registers expose full-width `0xFFFFFFFFL` masks.

## Dependencies

Primary dependencies visible from this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h` provides the matching `reg*` register addresses and `*_BASE_IDX` constants. Examples visible in the sibling file include `regCB_COLOR7_INFO`, `regCP_ME_CNTL`, `regGC_THROTTLE_CTRL`, and `regSPI_RESOURCE_RESERVE_CU_0`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc_11_5_0_offset.h` and this mask header, showing the normal pairing of address and field macros for GC 11.5.0 programming.
- AMDGPU SOC15 register helper macros, declared outside this chunk, define how `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` are combined.
- Hardware packet, firmware, and ASIC-family code for GC 11.5.0 depends on these generated definitions staying synchronized with the underlying register database. The file is not self-validating.

The chunk also depends structurally on neighboring parts of the same oversized header:

- The `CB_COLOR7_INFO` register starts before line 19746; this chunk only contains its `NUMBER_TYPE` and later field definitions plus masks.
- The `SPI_RESOURCE_RESERVE_CU_*` sequence continues after line 22229 with the remaining `SPI_RESOURCE_RESERVE_CU_3` masks and later CU indices.

## Risks And Edge Cases

- Manual edits are high risk because a one-bit shift or mask error silently redirects register programming to the wrong hardware field.
- The generated macro convention is part of the ABI between register headers and AMDGPU helper macros. Renaming a register or field macro can break compile-time consumers even if the numeric value is unchanged.
- The chunk mixes PF/VF and PF-only address blocks. Using PF-only fields in virtual-function paths can fail on SR-IOV systems or be intentionally delegated to the PF.
- Several controls affect reset, halt, step, cache invalidation, throttling, and debug/trap behavior. Incorrect writes can hang queues, lose context-save/debug state, misprogram cache invalidation, or disturb power throttling.
- Full-width masks such as `0xFFFFFFFFL` leave all validation to callers. There are no range checks in this header for base addresses, counters, indirect indices, or packed weight values.
- Repeated register families (`CB_COLOR[0-7]_*`, `PA_SC_BINNER_EVENT_CNTL_[0-3]`, CAC weight arrays, `SPI_RESOURCE_RESERVE_CU_*`) must remain numerically consistent across instances. Copy/paste or generator errors in one instance can be hard to detect by code review.
- The line range cuts through logical register groups. A merged report must avoid treating this chunk as the full `CB_COLOR7_INFO` or `SPI_RESOURCE_RESERVE_CU_*` definition set.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `CB_COLOR7_INFO`, including `FORMAT` and `LINEAR_GENERAL` shift definitions and the surrounding `CB_COLOR7_BASE`/view context.
- Earlier chunks are needed for `CB_COLOR0` through `CB_COLOR6` base/view/info/FDCC patterns and for any address-block comments that precede the color-buffer section.
- The following chunk is needed to finish `SPI_RESOURCE_RESERVE_CU_3`, continue the remaining `SPI_RESOURCE_RESERVE_CU_*` indices, and identify later `gc_pfonly2_spidec` registers.
- The complete register address mapping is outside this file in `gc_11_5_0_offset.h`; this chunk only names fields, not MMIO addresses.
- The hardware semantics of enum-valued fields such as format, number type, swizzle mode, resource type, throttle levels, and CAC signal IDs are not defined in this mask header and must be resolved from AMD register documentation, enum headers, or driver call sites.


### chunk_3f2da25ffe5d_0010 lines 22230-24960

# Chunk Research: chunk_3f2da25ffe5d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 22230-24960

## Scope

This chunk is a middle slice of the generated AMD GC 11.5.0 shader-mask header. It contains data-only C preprocessor definitions for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions visible in this range.

The chunk begins inside the `SPI_RESOURCE_RESERVE_CU_3` field group, at the mask definitions after that group's shift definitions were already emitted in the previous chunk. It then covers complete repeated SPI resource-reservation groups, a large `gc_gfxudec` command-processor/register-control address block, and the beginning/middle of the `gc_cprs64dec` RS64/MES/MEC/GFX command-processor block. The range ends inside `CP_GFX_RS64_GP1_HI0`: only the shift macro is visible; the corresponding mask macro is on the next line outside this chunk.

The requested range contains 2,090 visible `#define` lines. The two visible address-block markers are `gc_gfxudec` at line 22481 and `gc_cprs64dec` at line 23832.

## APIs And Data Defined

The public API surface is the macro namespace exported by this generated header. Consumers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the bit mask of that field.

These macros are consumed by AMDGPU register helpers and register-table code through token-pasting conventions, especially helpers that set or read fields by symbolic register and field names. The chunk does not define register offsets; those live in the matching `gc_11_5_0_offset.h`.

Major visible macro families:

- `SPI_RESOURCE_RESERVE_CU_3` through `SPI_RESOURCE_RESERVE_CU_15`: per-CU reserve fields for `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS`. `CU_3` is partial in this chunk; `CU_4` through `CU_15` are complete here.
- `SPI_RESOURCE_RESERVE_EN_CU_0` through `SPI_RESOURCE_RESERVE_EN_CU_15`: enable/type/queue masks for compute-unit resource reservation.
- `CP_EOP_*`, `CP_PIPE_STATS_*`, and many `CP_VGT_*`/`CP_PA_*` counter registers: end-of-pipe completion address/data/fence fields and low/high 64-bit pipeline statistics counters.
- `SCRATCH_REG0` through `SCRATCH_REG7`, `SCRATCH_REG_ATOMIC`, and `SCRATCH_REG_CMPSWAP_ATOMIC`: command-processor scratch data and atomic immediate/id/op fields.
- `CP_APPEND_*`, `CP_*ATOMIC*_PREOP_*`, `CP_ME_MC_*`, `CP_SIG_SEM_*`, and `CP_WAIT_SEM_*`: append/fence data, atomic pre-operation values, ME memory controller read/write controls, and semaphore wait/signal addressing.
- `CP_DMA_PFP_*`, `CP_DMA_ME_*`, `CP_DMA_CNTL`, and `CP_DMA_READ_TAGS`: command DMA controls for PFP and ME engines, including VMID, TMZ, cache policy, volatile bits, source/destination selectors, command byte count, address halves, and status/tag fields.
- `CP_PFP_IB_CONTROL`, `CP_PFP_LOAD_CONTROL`, `CP_SCRATCH_*`, `CP_RB_OFFSET`, `CP_IB*`, `CP_ST_*`, and command-address registers: indirect buffer, ring buffer, state/preamble buffer, and command-buffer metadata fields.
- `CP_EOP_DONE_EVENT_CNTL`, `CP_EOP_DONE_DATA_CNTL`, `CP_DB_*`, `CP_DRAW_INDX_INDR_*`, `CP_DISPATCH_INDR_*`, `CP_INDEX_*`, and `CP_SAMPLE_STATUS`: EOP event/data controls, draw/dispatch indirect addresses, index-base/type fields, and sampled graphics-pipeline activity bits.
- `CP_ME_COHER_*`: ME coherency control, base, size, and status fields.
- `RLC_GPM_PERF_COUNT_0/1` and `GRBM_GFX_INDEX`: RLC performance counter selectors and graphics broadcast/index routing fields.
- `VGT_*` and `GE_*`: primitive/index setup, instance/index limits, tessellation-ring memory, GE subgroup/primitive-group control, stereo, user VGPRs, VRS rate, fast-launch dimensions, and GS output primitive type.
- `PA_*`, `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `TA_CS_BC_BASE_ADDR*`, and `DB_OCCLUSION_COUNT*`: rasterizer/scissor/trap-screen state, shader trace user data, SQC cache invalidate/complete fields, texture/border-color base address fields, and occlusion counters.
- `GDS_*`: GDS read/write/burst, atomics, GWS resource state, ordered-append controls, streamout counters, and GS scratch data.
- `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL*`, and `SPI_ATTRIBUTE_RING_*`: SPI arbitration, power-save, timeout, wave-limit, GS throttle, and attribute-ring fields.
- `CP_MES_*`: MES RS64 program counter, interrupt vectors, control, pipe priorities, scratch/status/cause registers, cache control, timers/counters, doorbells, general-purpose registers, local apertures, interrupt data, and DC aperture tables.
- `CP_MEC_*`: MEC RS64 equivalents for program counter, vector, ISA mode, control, interrupts, timer compare, general-purpose registers, local apertures, interrupt data, and DC aperture tables.
- `CP_CPC_IC_OP_CNTL`, `CP_GFX_CNTL`, and `CP_GFX_RS64_*`: CPC instruction-cache controls, graphics engine selection/configuration, GFX RS64 interrupt/cache/local aperture/performance/timer/general-purpose fields. This family continues beyond the chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by hardware register/address block.

The typical consuming flow is indirect:

1. A GC 11.5.0 source file includes `gc_11_5_0_offset.h` and `gc_11_5_0_sh_mask.h`.
2. Driver code names a register and field through helper macros such as field-get/set/update helpers.
3. Token-pasting resolves the field name to the `__SHIFT` and `_MASK` macros in this header.
4. Register access helpers combine values with masks/shifts before MMIO reads or writes using offsets from the matching offset header.

Because these are compile-time constants, they affect runtime behavior only through the generated values used by later register access. A wrong bit position or mask can cause a later read-modify-write to alter the wrong hardware bits while still compiling cleanly.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for mutable hardware state owned by GC command, shader, geometry, rasterizer, cache, GDS, MES, MEC, and GFX RS64 blocks.

Visible hardware state represented by this slice includes:

- Per-CU SPI resource reservation and reservation-enable state.
- Command-processor EOP completion/fence state, append/fence state, scratch registers, atomic pre-operation values, semaphores, DMA engines, indirect-buffer metadata, and draw/dispatch indirect addressing.
- Graphics pipeline counters and activity/status bits for VGT, GE, PA, SC, DB, SQ/SQC, TA, and RLC/GRBM routing/performance facilities.
- GDS read/write, atomic, GWS, ordered append, and streamout accounting state.
- SPI scheduling, throttling, power-save, wave-limit, and attribute-ring configuration.
- MES/MEC/GFX RS64 execution state, including program counters, interrupt state, cache operations, timer compare registers, general-purpose registers, local address apertures, doorbells, DC apertures, and performance-counter selectors.

The visible macros encode both read-only status fields and writeable control fields. The header does not state access policy; consumers must rely on the hardware register specification and surrounding driver code to know whether a field is read-only, write-one-to-clear, latched status, or normal configuration.

## Dependencies

- The direct in-tree include found for this generated GC 11.5.0 mask header is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`, paired with `gc/gc_11_5_0_offset.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk supplies field layouts, while the offset header supplies register addresses.
- Field access depends on AMDGPU register helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, plus SOC15 MMIO helpers used by consumers. These helpers depend on exact token names ending in `__SHIFT` and `_MASK`.
- The generated header sits among closely related ASIC versions such as `gc_11_0_0_sh_mask.h`, `gc_11_0_3_sh_mask.h`, `gc_12_0_0_sh_mask.h`, and `gc_12_1_0_sh_mask.h`. Many fields have the same values across versions, but GC 11.5.0 must be treated as a distinct hardware contract.
- Hardware meaning depends on AMD GC/GFX register specifications not present in this chunk. Names expose likely roles, but reset values, access permissions, side effects, and legal enum values are external.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. Manual edits to a shift or mask can silently corrupt hardware programming even when the build succeeds.
- Macro names are part of the API. `REG_SET_FIELD`/`REG_GET_FIELD` style consumers rely on exact register and field spelling; renames or suffix changes are source-breaking.
- Shift/mask pairs must remain consistent. For a field with shift `n`, the mask must cover the intended bit range at that position. The chunk includes many single-bit control/status fields and many full-width `0xFFFFFFFFL` data fields.
- Repeated families must stay numerically regular where hardware expects instance repetition: CU 0-15 enable masks, MES/MEC DC aperture 0-15 base/mask/control triplets, MES/MEC interrupt data 16-31, and GDS streamout counter groups.
- Partial chunk boundaries can look like malformed groups. `SPI_RESOURCE_RESERVE_CU_3` lacks its shift definitions in this chunk, and `CP_GFX_RS64_GP1_HI0` lacks its mask definition in this chunk.
- Several masks intentionally cover reserved or unused bits, such as `RESERVED`, `UNUSED`, and `RSVD` fields. A cleanup pass must not remove these macros simply because they are not active feature fields; consumers or diagnostics may still name them.
- Address halves and aligned-low-address masks are easy to misuse. Many low-address fields start at bit 2 or bit 3 and mask off alignment bits, while high-address fields often expose only 8 or 16 bits.
- Status/control fields share registers in several families, such as cache invalidate/complete or doorbell enable/hit. Incorrect read-modify-write usage can acknowledge or clear hardware state unexpectedly, but access semantics cannot be derived from this header alone.
- The visible direct include is in gfxhub code, while much of this chunk names broader CP/SPI/GE/GDS/MES/MEC/GFX fields. Some fields may be present for generated completeness rather than direct use in this repository subset.

## Unresolved Cross-Chunk References

- Lines before 22230 contain the start of `SPI_RESOURCE_RESERVE_CU_3`, including its `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS` shift macros.
- Lines after 24960 contain `CP_GFX_RS64_GP1_HI0__RD_WR_SELECT_HI_MASK`, the remaining `CP_GFX_RS64_GP*` families, later RS64/GFX fields, and eventually the rest of the generated header.
- The `gc_gfxudec` block starts in this chunk but may have related register definitions in earlier/later chunks of the same file; only visible field groups were assessed here.
- The `gc_cprs64dec` block starts here and continues beyond the requested line range, so the whole MES/MEC/GFX RS64 register-map shape cannot be fully validated from this chunk.
- Register offsets, base indexes, and absolute MMIO address construction are outside this file's line range and require the matching `gc_11_5_0_offset.h` plus SOC15 base data.
- Runtime users for many visible CP/SPI/GDS/MES/MEC fields were not established inside the chunk. Their behavior must be checked against broader AMDGPU code and hardware documentation during a merged per-file pass.


### chunk_47071892250f_0011 lines 24961-27602

# Chunk Research: chunk_47071892250f_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 24961-27602

## Scope

This chunk is a middle slice of the generated AMD GC 11.5.0 shift/mask header. It contains C preprocessor constants for register bitfield shifts and masks, not executable C logic.

The requested range starts inside the `CP_GFX_RS64_GP1_HI0` definition: line 24960, outside this chunk, defines `CP_GFX_RS64_GP1_HI0__RD_WR_SELECT_HI__SHIFT`, while line 24961 contains only its matching `*_MASK`. The chunk then covers RS64 command processor general-purpose/debug register fields, RS64 DC aperture fields, GC cache/channel address blocks, performance counter data registers, and the beginning of performance counter select registers. It ends cleanly at the final mask for `SPI_PERFCOUNTER0_SELECT`; `SPI_PERFCOUNTER1_SELECT` begins on line 27603 outside this range.

Visible address-block markers in this slice are `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_gl1hdec`, `gc_perfddec`, and `gc_perfsdec`. The opening CP RS64 section before `gc_gl1dec` belongs to an address block that starts before this chunk.

## APIs And Data Defined

- The API surface is a set of public preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,109 visible `#define` lines and 521 comment/address-block marker lines.
- Shift macros provide bit positions as hex integer constants, commonly `0x0`, `0xa`, `0x10`, `0x14`, `0x18`, or `0x1c`.
- Mask macros provide 32-bit field masks with an `L` suffix, commonly full-width `0xFFFFFFFFL`, low 10-bit event masks `0x000003FFL`, and packed select masks such as `0x000FFC00L`, `0x00F00000L`, `0x0F000000L`, and `0xF0000000L`.

Major visible register families include:

- `CP_GFX_RS64_GP*`, `CP_GFX_RS64_INSTR_PNTR*`, `CP_GFX_RS64_PENDING_INTERRUPT*`, and `CP_GFX_RS64_INTERRUPT1`: RS64 graphics command processor scratch/state fields, instruction pointers, pending interrupt words, and interrupt status.
- `CP_GFX_RS64_DC_APERTURE{0..15}_{BASE,MASK,CNTL}{0,1}`: two banks of 16 data-cache aperture descriptors. Each aperture has full-width base/mask fields and a control register with `VMID` bits 0-3 and `BYPASS_MODE` bit 4.
- `GL1*`, `CH*`, `GL2C*`, `GL2A*`, and `GL1H*`: graphics cache/channel arbitration, DRAM burst, status, UTCL0, address match, cache control, clock/power gating override, writeback/invalidate, load-balance counter, and throttle fields.
- `*_PERFCOUNTER*_LO` and `*_PERFCOUNTER*_HI` under `gc_perfddec`: full-width performance counter data fields for CP, GRBM, GE, PA, SPI, PC, SQ/SQG, SX, GCEA, GDS, TA/TD/TCP, GL2/GL1, CH, CB/DB, RLC, RMI, GCR, PA_PH, UTCL1, GL1A/GL1H, and CHA blocks.
- `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN`: TCP performance counter filtering fields for shader engine, shader array, CU, SIMD, thread type, VMID, write mask, address masks, and filter enables.
- `gc_perfsdec` select/control registers from `CPG_PERFCOUNTER1_SELECT` through `SPI_PERFCOUNTER0_SELECT`: performance monitor event selection, counter modes, high selector bits, draw-window controls, and CP latency/window selection fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register access helpers and token-pasting macros elsewhere in the AMDGPU driver.

The typical consuming flow is:

1. GC 11.5.0 code includes `gc_11_5_0_offset.h` and this matching `gc_11_5_0_sh_mask.h`.
2. Code computes a register address from `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` in the offset header.
3. `REG_SET_FIELD`, `REG_GET_FIELD`, or related helpers paste the register and field names into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The helper shifts and masks a 32-bit MMIO value before `RREG32*`, `WREG32*`, or SOC15 register access macros read or write hardware.

This chunk therefore influences control flow indirectly. Incorrect fields can make later initialization, cache programming, performance monitoring, or debugging code branch on the wrong hardware state or write the wrong bits.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Consumers use these constants to modify GPU hardware register state in the command processor, GL1/GL2 cache blocks, channel/cache arbitration blocks, and performance monitor blocks.
- Full-width `*_LO`, `*_HI`, `DATA`, `BASE`, `MASK`, `PERFCOUNTER_LO`, and `PERFCOUNTER_HI` fields are pass-through 32-bit fields.
- Packed control/select registers rely on non-overlapping masks. Examples include performance select registers with two 10-bit event selectors, a 4-bit counter mode, and two 4-bit performance modes packed into one word.
- Repeated register shapes are part of the hardware contract: aperture 0-15 bank 0/1 descriptors, low/high counter halves, and select/select1 performance monitor pairs must remain positionally and semantically consistent.

## Dependencies

- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk supplies fields but not register offsets or base indexes.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both the GC 11.5.0 offset and sh/mask headers directly.
- The macros follow the AMDGPU register helper convention used by `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and related MMIO helpers.
- Adjacent ASIC headers such as `gc_11_0_0_sh_mask.h`, `gc_12_0_0_sh_mask.h`, and `gc_10_1_0_sh_mask.h` define similar register families, but this file is the GC 11.5.0-specific contract.
- Field semantics also depend on AMD hardware register documentation or the generator database used to produce the header; this generated header does not explain legal values for most enumerated fields.

## Risks And Invariants

- Exact macro names are part of the compile-time API. Renaming a register or field breaks token-pasting consumers even if the numeric value is unchanged.
- Mask/shift pairs must agree. A changed shift without the corresponding mask, or a mask copied from a different field width, would silently corrupt register updates.
- The first visible macro is an incomplete pair because the corresponding shift is on line 24960 outside the chunk. Chunk-local validators must not report `CP_GFX_RS64_GP1_HI0__RD_WR_SELECT_HI_MASK` as orphaned without checking the previous line.
- `CP_GFX_RS64_DC_APERTURE*` definitions repeat across 16 apertures and two banks. Copy/paste or generator mistakes in one index would compile but program the wrong aperture field.
- Performance counter select fields have a recurring layout: `PERF_SEL` at bits 0-9, a second selector at bits 10-19, `CNTR_MODE` at bits 20-23, and mode fields at bits 24-31. Some select1 registers omit `CNTR_MODE`, and later `PA_SC_PERFCOUNTER1_SELECT` through `PA_SC_PERFCOUNTER7_SELECT` expose only a single `PERF_SEL`; consumers must not assume every counter has the richer select layout.
- Full-width `0xFFFFFFFFL` masks are intentional for data/counter words. Automated checks should not treat them as suspicious just because no bitfield narrowing occurs.
- Many visible blocks are generated repeated hardware instances. Formatting-only edits are low value and high risk because register headers are usually regenerated from hardware descriptions.

## Unresolved Cross-Chunk References

- The containing address block and preceding `CP_GFX_RS64_GP1_HI0__RD_WR_SELECT_HI__SHIFT` definition are before this chunk.
- `SPI_PERFCOUNTER1_SELECT` and the rest of the SPI/performance select block are after line 27602.
- The offset/base-index side of every register in this chunk is outside this file slice in `gc_11_5_0_offset.h`.
- Consumers that set these fields, including broader GC/GFX initialization, cache control, performance monitoring, and debug paths, are outside the requested range.
- The authoritative generator or hardware database that defines legal field values, reset values, and reserved-bit rules is not visible in this chunk.


### chunk_f871fe55df84_0012 lines 27603-30098

# Chunk Research: chunk_f871fe55df84_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 27603-30098

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains C preprocessor constants for bitfield shifts and masks, not register offsets. The matching register addresses live in `gc_11_5_0_offset.h`.

The visible range starts at `SPI_PERFCOUNTER1_SELECT`, after the preceding chunk's `SPI_PERFCOUNTER0_SELECT` block, and ends inside `RLC_PG_DELAY` after `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT`. It is not a standalone complete header slice because the rest of `RLC_PG_DELAY` continues after line 30098.

The chunk covers 343 visible `//` register or address-block markers and 2,145 `#define` lines: 1,073 `__SHIFT` macros and 1,072 `_MASK` macros. The one-count mismatch is caused by the chunk ending before the mask for `RLC_PG_DELAY__POWER_UP_DELAY`.

## APIs And Data Defined

- The API surface is generated macro data in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros provide bit positions and bit masks for 32-bit GC register fields used by AMDGPU register helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`.
- Most masks are `L`-suffixed hexadecimal constants, commonly full-width `0xFFFFFFFFL`, low-bit masks such as `0x000003FFL`, or high-nibble masks such as `0xF0000000L`.
- The range contains no C functions, structs, enums, typedefs, inline helpers, variables, include guards, or executable statements.

Major visible register families include:

- Performance counter selector blocks for SPI, PC, SQ, SQG, SX, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CB, DB, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, and CHA.
- Repeated perfcounter selector layouts with fields such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, `PERF_MODE`, `PERF_MODE1`, `PERF_MODE2`, `PERF_MODE3`, and block-specific `SPM_MODE`.
- SQ/SQG performance and tracing controls: `SQG_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_CTRL`, `SQ_THREAD_TRACE_*`, draw/marker counters, dropped counters, and thread-trace buffer base/size/status fields.
- GCEA, SX, cache, texture, color/depth backend, and shader/cache performance monitor configuration fields.
- RLC streaming performance monitor and accumulator fields: ring base/size/pointers, segment sizing, mux select address/data, accumulator data/control RAM, status, mode, thresholds, pause/status, RSPM request/return, command/ack, and RLC perfmon selectors.
- `addressBlock` sections for `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.
- GRTAVFS/RTAVFS fields for target frequency/voltage, register access control/status, soft reset, PSM, clock control, and GRTAVFS ICG override.
- CP hypervisor and command-processor microcode/cache base fields for PFP, ME, MEC, CPC, MES, and GFX RS64 instruction/data base and bound registers.
- RLC control, status, timers, interrupts, clock counters, microcode control, GPM thread controls, RLCG doorbells, power-gating controls, clock-gating overrides, CGCG/CGLS controls, dynamic WGP power-gating status/request, and the first field of `RLC_PG_DELAY`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor expansion in consumers:

1. AMDGPU code includes the GC 11.5.0 offset header and this shift/mask header.
2. Code reads or prepares a 32-bit register value with helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, or related SOC15 register access macros.
3. Field helpers paste the register and field tokens into macros from this file. For example, a call shaped like `REG_SET_FIELD(v, RLC_PG_CNTL, SMU_HANDSHAKE_DISABLE, 1)` depends on `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE_MASK` and `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE__SHIFT`.
4. The helper clears the masked field, shifts the caller's value by the generated shift, masks it, and combines it into the register word; `REG_GET_FIELD()` performs the inverse mask-and-shift extraction.

The macros therefore steer hardware behavior indirectly. Incorrect field definitions can make otherwise valid driver control flow program the wrong bits for performance monitoring, SQ thread tracing, command-processor cache programming, RLC timers, RLCG doorbells, power gating, or clock gating.

## State And Data Effects

- The chunk has no mutable state and performs no MMIO itself.
- Its constants describe hardware register layout state. Consumers use them to interpret or update 32-bit values read from GC registers.
- Fields in this range affect performance counter event selection, counter modes, sample/accumulator routing, trace buffer configuration, trace status interpretation, CP microcode/cache address programming, RLC control/status reporting, RLC timers and interrupts, clock counters, doorbell data/status, GPM thread enable/priority, power-gating policy, and clock-gating override/control.
- Reserved-field masks are part of the state contract. Read-modify-write code must preserve reserved bits unless the hardware programming sequence explicitly requires otherwise.
- Several fields intentionally cover entire registers, for example `*_DATA_MASK`, timestamp/count fields, doorbell data fields, and WGP status/request masks.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; it supplies the `reg*`/address constants for the register names whose fields are described here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` directly includes both `gc/gc_11_5_0_offset.h` and `gc/gc_11_5_0_sh_mask.h` for GC 11.5.0 register access.
- Field manipulation depends on AMDGPU helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, plus SOC15 MMIO helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, and `SOC15_REG_OFFSET()`.
- The semantic meaning of performance counter event IDs is external to this chunk. This header gives selector field width and position, but not the event enumeration values placed into `PERF_SEL*`.
- Hardware behavior depends on GC 11.5.0 ASIC documentation or the generator database that produced this file; those sources are not present in this chunk.

## Risks And Invariants

- Exact token spelling is an API invariant. Consumers rely on preprocessor token pasting, so changing names such as `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE_MASK` or `SQ_THREAD_TRACE_CTRL__DRAW_EVENT_EN__SHIFT` breaks builds even if the numeric values are unchanged.
- Shift and mask pairs must stay aligned. A wrong shift with a correct-looking mask, or vice versa, silently extracts or updates the wrong bits.
- The chunk boundary leaves `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT` without its corresponding mask in this range. Local pair-checking must account for the next chunk.
- Repeated perfcounter blocks look mechanically similar but are not all identical. Some selectors expose only one `PERF_SEL`, others expose paired selectors and modes, and SQ selectors use a narrower `0x000001FFL` `PERF_SEL` mask plus `SPM_MODE`.
- Reserved masks should not be treated as writable feature fields. They document occupied bit ranges but usually require preservation across read-modify-write sequences.
- Some generated names are awkward but intentional API names, including lower-case field names like `addr`/`data`, mixed-case `Ultra_Low_Voltage_Enable`, misspelled `CGLS_REP_COMPANSAT_DELAY`, and double `MASK` names such as `RLC_DYN_PG_STATUS__PG_STATUS_WGP_MASK_MASK`.
- Full-width masks can represent payload data, status words, base/bound fragments, or counters. A tooling pass should not assume every `0xFFFFFFFFL` field has the same semantic access mode.
- Address-block comments mark generated grouping only. They do not open C scopes and cannot be used as compile-time namespaces.

## Unresolved Cross-Chunk References

- The preceding chunk contains `SPI_PERFCOUNTER0_SELECT`, which is the first register in the visible SPI perfcounter sequence.
- The following chunk contains the remainder of `RLC_PG_DELAY`, including `POWER_DOWN_DELAY`, `CMD_PROPAGATE_DELAY`, `MEM_SLEEP_DELAY`, and the masks for all visible delay fields.
- The rest of `gc_11_5_0_sh_mask.h` contains additional GC 11.5.0 fields and the final closing preprocessor structure of the header.
- The matching offsets in `gc_11_5_0_offset.h` are needed to resolve actual MMIO register addresses; this chunk only defines field layout inside a register value.
- The driver code that programs most visible RLC, CP, SQ thread-trace, and performance-monitor fields is outside this chunk. This report can identify field contracts but not validate the full hardware programming sequences.


### chunk_5f722cee2470_0013 lines 30099-32538

# Chunk Research: chunk_5f722cee2470_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 30099-32538

## Scope

This chunk is a generated AMD GC 11.5.0 ASIC register field mask header slice. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit offsets and `REGISTER__FIELD_MASK` bit masks for MMIO register fields. There are no functions, structs, runtime branches, loops, locks, or direct register reads/writes in this line range.

The range begins inside `RLC_PG_DELAY`, continues through a large RLC/RLCV/SMU/IMU register field section, crosses generated address-block markers for `gc_rlcsdec`, `gc_pfvfdec_rlc`, and `gc_pwrdec`, and ends inside `GFX_ICG_GL2A_CTRL`.

## Exported APIs and Macro Families

- The API surface is the macro namespace itself. Consumers combine these masks and shifts with companion register offset/base-index definitions and AMDGPU MMIO helpers to compose, extract, preserve, or test individual hardware fields.
- RLC power-gating and WGP fields include the visible tail of `RLC_PG_DELAY`, `RLC_WGP_STATUS`, `RLC_PG_ALWAYS_ON_WGP_MASK`, `RLC_MAX_PG_WGP`, `RLC_AUTO_PG_CTRL`, `RLC_STATIC_PG_STATUS`, and `RLC_PG_DELAY_3`. These describe WGP work/power state, always-on and max-powered-up WGP masks, automatic power-gating enable/wakeup thresholds, and power/clock-gating delay values.
- RLC SERDES fields include read-index/data registers, broadcast/mask/control/data registers, and busy/read-pending state for center hubs and shader engines.
- RLC GPM, GPR, interrupt, SRM, and semaphore families expose general-purpose data registers, interrupt disable/force/status fields, legacy interrupt change bits, SRM enable/auto-increment/FIFO/address/data/stat/command/abort fields, and four semaphore data registers.
- UTCL1 and translation/error fields include GPM/SPM UTCL1 control registers, busy/stall status, fault/retry/PRT status, translated request error VMID/address fields, and per-thread GPM error registers.
- RLC CGCG/CGLS and timing/counter fields include 3D clock-gating controls, ramp units/delays, PACE interrupt/timer fields, captured GPU clock count and LSB/MSB counters, SPM clock counters, and memory-sleep control.
- RLC-to-interface, CP, and SMU fields include `RLC_R2I_CNTL_*`, `RLC_SMU_CLK_REQ`, CP stat invalidation status/control, SMU response/safe-mode/message/command/argument registers, and RLCV command/safe-mode fields.
- Shader profiling and SPP fields include enable/pause/power optimization, shader-profile and SSF capture enables, per-stage thresholds, inflight read address/data, profile info, global shader ID validity, SPP busy status, PVT level counters/max, stall-state update, PBB info, reset, and SPP CAM address/data/ext address/ext data.
- Doorbell and monitor fields include RLCP doorbell range/control/status/data pairs, XT doorbell range/control/status/data pairs, and CPAXI doorbell monitor control/status/data registers.
- Residency and interrupt-handler state fields include CAC mask control, power/clock/deep-sleep/ULV/PCC/general residency counter control/event/reference registers, GFX IH client control/arbiter/client status fields, and SPM global/SE delay indirect address/data pairs.
- XT core and IMU fields include LX6 control, XT core status/interrupt/fault/reset-vector/reserved registers, XT interrupt vector force/clear/mux controls, and IMU bootload address/size/misc/reset-vector fields.
- The `gc_rlcsdec` block contributes `RLC_GPM_STAT`. The `gc_pfvfdec_rlc` block contributes PF/VF-facing safe mode, SPM sample/MC/interrupt/info registers, CSIB address/length fields, CP scheduler/EOF/spare/PACE interrupt fields, and RLCV spare interrupt fields.
- The `gc_pwrdec` block starts power and clock-gating register definitions: `CGTS_TCC_DISABLE`, SPI/PC/BCI ICG controls, many `CGTT_*_CLK_CTRL` controls for graphics front-end blocks, SQ/TA/TD/GDS/DB/CB/GL2A clock-gating controls, and soft override/perf/stall/hysteresis fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The implied programming model is hardware register programming by code outside this header:

- Register writers use offset macros from companion headers plus these field definitions to build read-modify-write values. Single-bit enable/status/clear fields are tested with masks; multi-bit selectors and counters are shifted into masked positions.
- Power-gating and clock-gating programming is staged around enable bits, delay/hysteresis fields, max/always-on masks, busy/status bits, and soft override fields. Callers must preserve reserved bits and respect hardware sequencing that is not encoded here.
- SERDES, SRM, SPP CAM, SPM delay, and similar indirect/indexed interfaces imply index-or-address selection followed by data access, status polling, or FIFO empty/full checks.
- Interrupt and event fields imply a service flow: mask/disable or force interrupts, observe status/change bits, acknowledge or clear using hardware-specific semantics, then re-enable if appropriate.
- Doorbell ranges and control fields imply setup of address windows and mode/ID filtering before doorbell data/status registers are meaningful.
- Residency counters and GPU clock counters imply enable/capture/read flows, with event/reference counter fields split across related registers.

## State Represented

The macros describe hardware-owned state and bit layout, not C state. Visible state categories include:

- RLC/WGP power state: work pending masks, dynamic/static power status, auto power-gating controls, delay values, always-on WGP masks, and maximum powered WGP limits.
- RLC microcontroller/service state: GPM scratch registers, SRM command FIFO state, semaphores, R2I controls, LX6/XT core status, safe mode, SMU message/command/response/argument state, and IMU bootload/reset settings.
- Fault and memory-translation state: UTCL1 busy/stall bits, fault/retry/PRT detection and IDs, translated request error VMID and address fields, and retry/drop/bypass/invalidate/snoop controls.
- Profiling/debug state: SPP enable and pause state, shader profile stage enables and start/stop conditions, SSF capture and thresholds, PVT counters, profile CAM state, inflight readback, GPU clock counters, and SPM delay/counter registers.
- Interrupt and notification state: GPM, PACE, EOF, spare, RLCV, SPM, IH client, and doorbell status/control fields.
- Power/clock management state: residency counter controls/events/references, CGTS TCC disable state, per-block CGTT/ICG on-delay, off-hysteresis, perf enable, MGLS/soft-stall/soft-override bits, and GL2A client override fields.

## Dependencies and Consumers

This header slice depends only on C preprocessing and the generated AMD ASIC register naming convention. It must be paired with the matching GC 11.5.0 register offset/base-index headers to locate the actual MMIO registers. It also depends on driver-side register access helpers to apply shifts and masks correctly.

Likely consumers are AMDGPU graphics, RLC, power-management, profiling, interrupt, virtualization/PF-VF, SMU, and debug code paths that program GC 11.5.0 hardware. This chunk does not define legal enum values, reset defaults, units for delays or counters, write-one-to-clear behavior, polling timeouts, ownership rules, or power-domain prerequisites.

## Risks

- The range starts in the middle of `RLC_PG_DELAY`: the comment and `POWER_UP_DELAY__SHIFT` are immediately before the requested line range, while the matching `POWER_UP_DELAY_MASK` is inside it. A chunk-only reader can see an incomplete register definition.
- The range ends in the middle of `GFX_ICG_GL2A_CTRL`: masks for `CLIENT5_OVERRIDE` through `CLIENT15_OVERRIDE` continue after line 32538. A chunk-only reader cannot fully reconstruct that register.
- These constants directly define MMIO bit positions. Any wrong mask/shift or signedness mistake around high-bit masks such as `0x80000000L` can alter unrelated hardware fields.
- Many registers mix reserved bits with control/status fields. Callers must avoid writing reserved bits unless a hardware sequence explicitly requires a full-register value.
- Status, clear, force, disable, interrupt, FIFO, busy, and command fields are adjacent to ordinary configuration fields, but this header does not encode which fields are read-only, write-one-to-clear, sticky, self-clearing, or timing-sensitive.
- Repeated register families, especially GPM/SPM UTCL1, RLCP/XT doorbells, residency counters, and CGTT/ICG clock controls, invite copy/paste drift. Consumers should not assume all similarly named fields have identical widths without checking each macro.
- Multi-bit selectors and counters expose only field width and location. Valid values for doorbell modes, shader-profile start/stop conditions, SMU messages/commands, SPM/IH controls, clock-gating overrides, and GL2A clients must come from driver code or hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 30099 define the start of `RLC_PG_DELAY`, earlier dynamic power-gating registers, and the missing `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT`.
- Lines after 32538 complete `GFX_ICG_GL2A_CTRL` and continue into later `CGTT_*` clock-control registers, beginning with `CGTT_CP_CLK_CTRL`.
- Companion GC 11.5.0 offset/base-index headers are needed to bind these field masks to register addresses.
- Driver source outside this generated header is needed to resolve valid enum values, reset values, clear/ack semantics, indirect access order, synchronization requirements, and which blocks own each register in bare-metal versus PF/VF contexts.


### chunk_66092e04f148_0014 lines 32539-35066

# Chunk Research: chunk_66092e04f148_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 32539-35066

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains C preprocessor constants for register bitfields, not executable driver code. The range begins in the trailing mask definitions for `GFX_ICG_GL2A_CTRL` clients 5-15, then covers GC power/clock gating, hypdec remap/status/control registers, PSP-visible command processor/debug/CAM registers, GFX IMU mailbox/interrupt/control registers, GC CAC accumulator registers, LUT programming fields, fixed-pattern counters, and the start of `HW_LUT_UPDATE_STATUS`.

The chunk has 2,152 visible `#define` lines across 361 register-name blocks. Most blocks define paired `__SHIFT` and `_MASK` macros for a field, with naming shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. It has no structs, enums, functions, inline helpers, or include-guard boundaries.

## APIs And Data Defined

- The exported API surface is generated macro data consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and raw mask operations. These macros define bit positions and masks; the matching register offsets are in `gc_11_5_0_offset.h`.
- The opening lines complete the previous `GFX_ICG_GL2A_CTRL` register block with `CLIENT5_OVERRIDE_MASK` through `CLIENT15_OVERRIDE_MASK`. The corresponding shifts and earlier masks are outside this chunk.
- `CGTT_*_CLK_CTRL` blocks define clock-gating and soft-stall overrides for CP/CPF/CPC/RLC/SC/PH-style units. Common fields include `OFF_HYSTERESIS`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE_*`, and many per-subunit SC/PBB stall and clock override bits.
- `GFX_ICG_*`, `GCEA_ICG_CTRL`, `GL1*`, `CHI_CHR_MGCG_OVERRIDE`, `ICG_*`, and `GFX_ICG_UTCL1_CTRL` blocks expose idle clock-gating override masks for graphics cache, crossbar, shader/cache, LDS, GL2, TCP, RMI, GCR, CHC, and related clients.
- The `gc_hypdec` address block starts at line 33290. It includes selectors/data registers such as `GFX_PIPE_PRIORITY`, `GRBM_GFX_INDEX_SR_SELECT/DATA`, `GRBM_GFX_CNTL_SR_SELECT/DATA`, remap controls for SE/SA/WGP/RB, SDMA status/busy bits, RLC semaphore/status/clock/pace/interrupt fields, RLC microcode/IRAM/DRAM/scratch address-data windows, pipe steering registers, and user-visible shader/RB/TCC configuration masks.
- The `gc_pspdec` address block defines CP/MES/MEC/GFX RS64 debug memory index/data pairs, PSP debug fields, GRBM security/CAM index/data fields, and high/upper CAM data fields.
- The `gc_gfx_imu_gfx_imudec` address block defines IMU-host communication and control fields. It includes `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47` full-width data masks, mailbox access-control fields, RLC/SoC command and status fields, scratch registers, timestamp/GTS offset fields, PIC interrupt mask/level/edge/status blocks, interrupt priorities, IH control/status, clock/doorbell/RLC throttle/DPM/fence/core/reset/power-good controls, RAM address/data windows, and GFX IH gasket control.
- The `gc_gfx_imu_gfx_imu_pspdec` address block contributes IMU instruction RAM address/data fields.
- The `gccacind` address block defines GC CAC identification/control and many full-width `ACCUMULATOR_31_0` fields for CP, EA, UTCL2 router/VML2/walker/ATCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, and RLC accumulator registers.
- LUT blocks define compact packed pattern fields for transitions such as `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, and `PWRBRK_RELEASE_TO_STALL_LUT_*`. Release-to-stall and power-break release-to-stall fields use 3-bit pattern masks packed every 4 bits; stall-to-release fields use 5-bit masks packed every 8 bits.
- `FIXED_PATTERN_PERF_COUNTER_1` through `FIXED_PATTERN_PERF_COUNTER_10` define 17-bit `PERF_COUNTER` fields.
- The final visible block starts `HW_LUT_UPDATE_STATUS` and includes shifts through `UPDATE_TABLE_2_ERROR__SHIFT`; the rest of this status register is outside the requested line range.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants that later driver code uses to construct bitfield values or decode register contents.

The typical consuming flow is:

1. GC 11.5.0 code includes `gc_11_5_0_offset.h` and `gc_11_5_0_sh_mask.h`.
2. A driver path reads or builds a 32-bit register value using a `reg...` offset macro from the offset header.
3. `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, or direct mask logic token-pastes the register and field names from this header.
4. The generated shift/mask selects the intended hardware field before MMIO read/write helpers touch device state.

Because this header is data-only, behavior changes only indirectly. A wrong field value here can make otherwise valid driver control flow program the wrong bits for clock gating, IMU mailbox/debug setup, interrupt routing, RLC/pipe steering, remap configuration, CAC accounting, or LUT update status handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no memory or MMIO access.
- Consumer-visible state includes GC power and clock gating overrides, graphics cache/client gating, SDMA/RLC status surfaces, GRBM remap and CAM data windows, GFX IMU mailbox and control state, PIC/IH interrupt state, IMU RAM access windows, CAC accumulator values, packed transition LUT patterns, fixed-pattern counters, and hardware LUT update status bits.
- Many status/data registers are full-width fields with `0xFFFFFFFFL` masks. These indicate that consumers should treat the whole 32-bit register as the field value, not as a narrow bit flag.
- Several control blocks use paired low-bit flags and wider packed subfields. For example, `GFX_IMU_PIC_INT_*` blocks expose one bit per interrupt source, while LUT and access-control blocks pack small multi-bit fields at regular offsets.
- The chunk crosses generated address-block boundaries: it starts under the prior `gc_pwrdec` block, then enters `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes this exact shift/mask header with `gc_11_5_0_offset.h`; its GCVM paths show the canonical `REG_SET_FIELD` and `REG_GET_FIELD` consumption pattern for generated GC masks.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk supplies only fields, not register addresses.
- Register helper macros and MMIO helpers come from the AMDGPU/SOC15 stack, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and `WREG32_FIELD15_PREREG`.
- IMU logic in files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c` uses the same `regGFX_IMU_*` register family and firmware names for GC 11.5.x devices, although that file includes the GC 11.0.0 generated headers in this tree.
- Family selection for GC 11.5.0 is visible in discovery/display code via `AMDGPU_FAMILY_GC_11_5_0`; those paths determine when this ASIC register contract is relevant.
- Neighbor generated GC headers for other ASIC versions contain similar field families. They are useful for comparison but are not interchangeable because masks and shifts are part of the hardware ABI for a specific IP version.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any mask or shift edit can silently corrupt MMIO bitfield programming while still compiling.
- `__SHIFT` and `_MASK` pairs must remain synchronized. Consumers usually rely on both through token-pasting macros; a missing or renamed half breaks compilation, while a numerically inconsistent pair can corrupt hardware state.
- Cross-chunk boundaries are incomplete. The first visible lines are only the tail masks for `GFX_ICG_GL2A_CTRL`, and the last visible lines are only the first shifts for `HW_LUT_UPDATE_STATUS`.
- Full-width masks such as `0xFFFFFFFFL` are intentional for data, accumulator, RAM, mailbox, scratch, and status registers. Automated lint should not treat them as suspicious overflow or overly broad masks.
- Many fields are packed with deliberate gaps. LUT fields, interrupt-priority fields, access-control fields, and update-status error-step fields do not necessarily cover every bit.
- Repeated register families are easy to miscompare: `GFX_IMU_C2PMSG_*`, `GFX_IMU_SCRATCH_*`, `GC_CAC_ACC_*`, `FIXED_PATTERN_PERF_COUNTER_*`, and LUT ranges are regular but not semantically identical.
- Clock-gating override fields can affect power/performance and hang-debug behavior. A copied field from a nearby block may compile but target a different graphics subunit.
- Generated comments such as `addressBlock:` are the only local grouping metadata in this header slice; losing them would make later audit and merge work harder even though C compilation may still succeed.

## Unresolved Cross-Chunk References

- Lines before 32539 contain the beginning of `GFX_ICG_GL2A_CTRL`, including its comment, shifts, and masks through `CLIENT4_OVERRIDE_MASK`.
- Lines after 35066 contain the rest of `HW_LUT_UPDATE_STATUS`, including additional update-table shifts and all visible masks for the status register.
- The exact register addresses and base indices are outside this file slice and must be resolved through `gc_11_5_0_offset.h` and SOC15 base-address machinery.
- The runtime semantics of several hardware mechanisms are only inferable from names here. For example, the precise meanings of IMU mailbox access levels, RLC pace fields, CAC accumulator units, and LUT pattern encodings require consuming code or AMD register documentation outside this chunk.
- This chunk does not show the include guard start/end or any generator metadata beyond register and address-block comments, so standalone-header validity cannot be established from this range alone.


### chunk_7eb8af97d82f_0015 lines 35067-36579

# Chunk Research: chunk_7eb8af97d82f_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 35067-36579

## Scope

This chunk is the final segment of a generated AMD GC 11.5.0 register bitfield mask header. It contains only C preprocessor `#define` constants for register field shifts and already-positioned masks. There are no functions, structs, enums, local includes, or executable statements in this line range.

The range starts in the middle of the `HW_LUT_UPDATE_STATUS` register definition, then defines the complete `secacind` address block visible here, a large `grtavfsind` RTAVFS register table from `RTAVFS_REG0` through `RTAVFS_REG194`, and the beginning/end of the `sqind` wave/debug register mask table. It reaches the header's closing `#endif`.

## APIs And Constants

The exported API is a macro namespace consumed by AMDGPU register access code. Each visible hardware field is represented with the conventional generated pair:

- `<REGISTER>__<FIELD>__SHIFT`, the low bit index for the field.
- `<REGISTER>__<FIELD>_MASK`, the field mask already shifted into register position.

The opening fragment completes most of `HW_LUT_UPDATE_STATUS`, with done/error/error-step fields for hardware update tables 1 through 5. Because the chunk starts at line 35067, the first two shift definitions for table 1 and part of table 2 are in the previous chunk, while the masks for all five tables are present here.

The `secacind` block is small:

- `SE_CAC_ID` defines `CAC_BLOCK_ID` and `CAC_SIGNAL_ID`.
- `SE_CAC_CNTL` defines a 16-bit `CAC_THRESHOLD`.

The `grtavfsind` block dominates the chunk and exports RTAVFS field masks for a voltage/frequency and CPO-control register bank:

- `RTAVFS_REG0` through `RTAVFS_REG4` define zone start/stop count pairs for zones 0 through 4.
- `RTAVFS_REG5` through `RTAVFS_REG14` define full-width zone enable masks split as `EN0` and `EN1` for zones 0 through 4.
- `RTAVFS_REG15` through `RTAVFS_REG18` define four VF points, each with a low 16-bit frequency count and high 16-bit voltage code.
- `RTAVFS_REG19` defines five guard-band zone fields packed into one word.
- `RTAVFS_REG20` through `RTAVFS_REG24` define per-zone CPO average divider fields 0 through 7, a final divider field, and reserved upper bits.
- `RTAVFS_REG25` through `RTAVFS_REG27` are full-width reserved registers.
- `RTAVFS_REG28` through `RTAVFS_REG30` define zone intercept fields.
- `RTAVFS_REG31` defines global CPO clock divider fields.
- `RTAVFS_REG32` through `RTAVFS_REG42` define RTAVFS FSM timing/count fields such as startup, reset CPOs, start CPOs, ripple counter completion, voltage ready, target voltage ready, stop CPOs, and wait-for-ack counts.
- `RTAVFS_REG43` through `RTAVFS_REG48` define PI/controller tuning and voltage-code controls: Kp/Ki values, binary search and hardware calibration selection, voltage regulator enable/override controls, PI anti-windup/shift/error controls, PI voltage min/max/error masks, and loop iteration/error thresholds.
- `RTAVFS_REG49` and `RTAVFS_REG50` define PSM measurement and averaging controls for VDD and VREG.
- `RTAVFS_REG51` through `RTAVFS_REG53` expose AVFS enable/update controls and PSM output values.
- `RTAVFS_REG54` through `RTAVFS_REG117` define CPO start/stop count pairs for CPO indices 0 through 63.
- `RTAVFS_REG118` and `RTAVFS_REG119` define full-width CPO enable bitmaps, together covering 64 CPOs.
- `RTAVFS_REG120` defines CPO average divider fields and a final divider field for the CPO table.
- `RTAVFS_REG121` exposes zone-in-use status bits and a high-nibble RTAVFS error code.
- `RTAVFS_REG122` through `RTAVFS_REG185` define ripple counter readback fields for CPO indices 0 through 63.
- `RTAVFS_REG186` and `RTAVFS_REG187` define target/current frequency count override values plus override-select bits.
- `RTAVFS_REG188` only exposes an upper reserved mask from bit 22 upward.
- `RTAVFS_REG189` defines PI and binary-search voltage-code readbacks plus VDD regulator status bits.
- `RTAVFS_REG190` defines control/debug fields such as ignore RLC request, ripple-counter output selection, run loop, save/restore CPO weights, and reset retention registers.
- `RTAVFS_REG191` defines stop-at-state debug controls for RTAVFS FSM milestones.
- `RTAVFS_REG192` defines scaled CPO count and final minimum CPO count.
- `RTAVFS_REG193` defines the RTAVFS FSM state field.
- `RTAVFS_REG194` defines a full-width ripple counter readback field.

The `sqind` block defines shader queue debug and wave-state register fields:

- `SQ_DEBUG_STS_LOCAL` reports local busy state, wave level, and busy subunits for SQ, IS, IB, arbiter, export, BR message, and VM.
- `SQ_DEBUG_CTRL_LOCAL` exposes an 8-bit unused field.
- `SQ_WAVE_ACTIVE` and `SQ_WAVE_VALID_AND_IDLE` expose 20-bit wave slot masks.
- `SQ_WAVE_MODE` defines floating-point mode, trap/exception enable, wave end, FP16 overflow, and disable-performance fields.
- `SQ_WAVE_STATUS` defines wave condition/status bits including SCC, SPI/user priority, privilege, trap and trace enables, export ready, EXEC/VCC zero, barrier/halt/trap state, validity, ECC, performance, OREO conflict, fatal halt, VGPR/LDS/export requirements, idle, and scratch enable.
- `SQ_WAVE_TRAPSTS` defines exception, save-context, illegal instruction, buffer out-of-bounds, host trap, wave start/end, performance snapshot, trap-after-instruction, and UTC error fields.
- `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_IB_STS2`, and `SQ_WAVE_IB_DBG1` define allocation and instruction-buffer/debug counters or mode bits.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI` define the low 32 bits and high 16 bits of the wave PC.
- `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_FLAT_SCRATCH_LO`, `SQ_WAVE_FLAT_SCRATCH_HI`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI` define full-width data-style fields.
- `SQ_WAVE_HW_ID1` and `SQ_WAVE_HW_ID2` define hardware identity fields for wave, SIMD, WGP, shader array, shader engine, dispatch rate, queue, pipe, ME, state, workgroup, and VM.
- `SQ_WAVE_POPS_PACKER`, `SQ_WAVE_SCHED_MODE`, and `SQ_WAVE_SHADER_CYCLES` define POPS packer enable/id, dependency scheduling mode, and shader cycle count fields.

## Control Flow

There is no runtime control flow. The only flow is generated declaration order:

1. Finish the `HW_LUT_UPDATE_STATUS` field table that began before this chunk.
2. Enter `secacind` and define CAC ID/control bitfields.
3. Enter `grtavfsind` and emit a long RTAVFS register map in numeric register order.
4. Enter `sqind` and emit SQ debug/wave-state bitfields.
5. Close the header with `#endif`.

Downstream C code supplies all actual control flow by reading or writing hardware registers with the paired address macros and these field masks.

## State

This chunk does not allocate or mutate C state. Its compile-time state is the set of macro bindings introduced into any translation unit that includes the header.

The represented hardware state is substantial:

- `HW_LUT_UPDATE_STATUS` describes completion and error state for hardware LUT/table update operations.
- `SE_CAC_*` describes selected CAC block/signal IDs and threshold programming.
- `RTAVFS_REG*` describes adaptive voltage/frequency control state, including zone configuration, CPO enable/start/stop/ripple count state, PI loop coefficients, voltage-code overrides/readbacks, PSM measurement controls, FSM status, and debug stop controls.
- `SQ_*` describes SQ local debug state and per-wave architectural/debug state, including mode/status/trap flags, program counter, allocation state, wait counters, scratch state, hardware IDs, TTMP registers, M0, and EXEC mask.

Because the header only exposes bit positions, it does not indicate whether each field is read-only, write-only, read/write, write-one-to-clear, sticky, or side-effectful.

## Dependencies

These macros depend on the generated GC 11.5.0 hardware register specification. Correct use also depends on adjacent generated headers that provide register offsets and access paths. In this ASIC register family, `_sh_mask.h` field macros are typically paired with offset/address headers such as `*_d.h` or related generated register headers.

Consumers also depend on AMDGPU helper macros and register access functions outside this file, such as helpers that combine masks/shifts into register values and indirect accessors for address blocks like `secacind`, `grtavfsind`, and `sqind`. A repository search shows SQ wave registers such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_HW_ID1`, and `ixSQ_WAVE_TRAPSTS` are read by AMDGPU GFX debug/register-dump paths across several generations, including `gfx_v11_0.c`; this chunk supplies the field decode masks, not the reads themselves.

The meaning of many names is hardware-specific and not defined in this file. Examples include RTAVFS, CPO, PSM, PI, RLC, CAC, SQ, IB, WGP, SIMD, POPS, TTMP, EXEC, and OREO. Correct interpretation requires AMD GPU hardware documentation or surrounding driver code.

## Risks And Edge Cases

- The chunk starts mid-register. `HW_LUT_UPDATE_STATUS__UPDATE_TABLE_1_*__SHIFT` and part of table 2's shift definitions precede line 35067, so any chunk-local extraction of that register is incomplete.
- Reserved fields are exposed as normal masks, especially throughout the RTAVFS table. Register writes must preserve reserved bits unless hardware documentation explicitly requires otherwise.
- Full-width masks use `0xFFFFFFFFL`; parsers outside the kernel should treat these as unsigned 32-bit register masks and avoid signed-width assumptions.
- The RTAVFS block is highly repetitive. Off-by-one mistakes are easy when translating between register number and CPO index: start/stop count pairs appear for CPO0-CPO63 in `RTAVFS_REG54`-`RTAVFS_REG117`, while ripple count readbacks for CPO0-CPO63 appear in `RTAVFS_REG122`-`RTAVFS_REG185`.
- `RTAVFS_REG188` only defines a reserved field covering bits 22-31. The lower bits either belong to fields omitted by generation or are intentionally not named here; this cannot be resolved from the chunk alone.
- Several fields imply debug or control side effects, including RTAVFS run-loop, save/restore CPO weights, reset retention registers, stop-at-state controls, wave trap/status fields, and `SQ_WAVE_FLUSH_IB`. The header does not encode access semantics.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI` split the wave program counter across two registers; readers need a consistent sampling strategy if the wave can advance between reads.
- `SQ_WAVE_STATUS` for GC 11.5.0 includes fields not present in some older generated headers, such as `OREO_CONFLICT`, `NO_VGPRS`, `LDS_PARAM_READY`, `MUST_GS_ALLOC`, `IDLE`, and `SCRATCH_EN`. Cross-generation code must avoid assuming identical masks.
- Wave identity fields in `SQ_WAVE_HW_ID1`/`SQ_WAVE_HW_ID2` are packed with topology-dependent widths. Interpreting WGP, SA, SE, queue, pipe, ME, state, workgroup, and VM IDs requires the active ASIC topology and any harvesting configuration.

## Unresolved Cross-Chunk References

- The beginning of `HW_LUT_UPDATE_STATUS`, including earlier shift definitions, is in the preceding chunk.
- The corresponding register address/index macros for `HW_LUT_UPDATE_STATUS`, `SE_CAC_*`, `RTAVFS_REG*`, and `SQ_*` are outside this line range.
- The previous address block before `secacind` and the register group that owns `HW_LUT_UPDATE_STATUS` are not identifiable from this chunk alone.
- Accessor code for CAC, RTAVFS, SQ wave debug, and LUT update status is outside this chunk.
- Hardware access semantics for RTAVFS control/debug fields and SQ trap/flush/status fields are not present in this generated mask header.
- The file closes at line 36579, so no later chunk in this source file can add more definitions after `SQ_WAVE_EXEC_HI`; unresolved items require earlier chunks or paired generated headers.

