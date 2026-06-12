# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_56d719d58ca5_0001: lines 1-2516
- chunk_be9374a16d52_0002: lines 2517-4993
- chunk_61f61eaf9a42_0003: lines 4994-7475
- chunk_44010723fd04_0004: lines 7476-7483

## Synthesized Findings

### chunk_56d719d58ca5_0001 lines 1-2516

# Chunk Research: chunk_56d719d58ca5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 1-2516

## Scope

This chunk is the opening slice of the generated AMD GC 9.1 register-offset header. It contains the AMD MIT-style license, opens the `_gc_9_1_OFFSET_HEADER` include guard, and defines memory-mapped graphics-core register offset macros plus matching `*_BASE_IDX` selector macros.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It covers early-to-mid GC address blocks from `gc_grbmdec` through the start of `gc_shdec`, including GRBM, CP, PA/VGT/WD, SQ/SQC, shader/SPI front-end controls, texture/GDS/RB blocks, GCEA/RMI/debug ports, UTCL2/VM address translation blocks, TC/TCP/TCC/TCA cache blocks, pixel/vertex/geometry/local shader register windows, common shader user data, and the beginning of compute dispatch registers. The chunk ends at the paired macro for `mmCOMPUTE_STATIC_THREAD_MGMT_SE3`; additional compute registers continue on line 2517 and later.

## APIs And Data Defined

- The exported API is a large set of preprocessor constants named `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants are register offsets within the GC register map. Examples in this chunk include `mmGRBM_CNTL 0x0000`, `mmCP_ME_CNTL 0x01b6`, `mmGB_ADDR_CONFIG 0x063e`, `mmVM_CONTEXT0_CNTL 0x0880`, `mmSPI_SHADER_PGM_RSRC3_PS 0x0c07`, and `mmCOMPUTE_DISPATCH_INITIATOR 0x0e00`.
- `mm<REGISTER>_BASE_IDX` constants provide the generated base-address segment selector consumed by SOC15 register-address macros. Every visible register offset macro in this range has a visible companion `*_BASE_IDX`, and all visible base-index values are `0`.
- The chunk contains 2,419 `#define` lines: one include-guard define, 1,209 register-offset macros, and 1,209 matching base-index macros.
- Address-block comments partition the constants by hardware decoder region. Visible blocks and base comments include `gc_grbmdec` at `0x8000`, `gc_cpdec` at `0x8200`, `gc_padec` at `0x8800`, `gc_sqdec` at `0x8c00`, `gc_shsdec` at `0x9000`, `gc_tpdec` at `0x9400`, `gc_gdsdec` at `0x9700`, `gc_rbdec` at `0x9800`, `gc_ea_gceadec2` at `0x9c00`, `gc_rmi_rmidec` at `0x9e00`, `gc_dbgu_gfx_dbgudec` at `0x9f00`, UTCL2/VM blocks from `0xa000` through `0xa600`, `gc_ea_gceadec` at `0xa800`, `gc_tcdec` at `0xac00`, and `gc_shdec` at `0xb000`.

Major visible register families include:

- GRBM global graphics management: control, status, per-SE status, soft reset, clock gating, traps, scratch registers, IOV/RSMU errors, UTCL2 invalidation ranges, and chip revision.
- CP command processor and MEC/CPC/CPF state: status/busy/stall registers, instruction pointers, ring read pointers, queue thresholds, ROQ/STQ/MEQ availability, command index/data, and CE queue statistics.
- PA/VGT/WD geometry pipeline registers: vertex/vector eject, DMA FIFO depths and controls, primitive config, shader-array config, UTCL1 controls/status, binner event/perf controls, trap-screen locks, and scan-converter enhancements.
- SQ/SQC shader core registers: runtime/config controls, shader trap base/memory addresses, indirect access registers, timestamps, instruction-category decode aliases at shared offsets, EDC counters, thread-trace words, resource descriptor words, scratch words, and instruction/data cache UTCL1 controls/status.
- SPI/SX shader interpolation and wavefront control: shader front-end controls, pixel shader CU enable, wave lifetime limits/status, live wave counters, trap screen registers, GDS credits, and export/scoreboard sizing.
- Texture, GDS, render backend, and cache blocks: TD/TA controls/status, GDS fault/EDC/DSM registers, DB/CB/GB tiling and backend registers, TC/TCP/TCC/TCA cache controls, policies, EDC counters, writeback/invalidate, and soft reset.
- VM/UTCL2 and memory-aperture configuration: ATC L2 controls/status, VM L2 protection/fault/default addresses, VM contexts 0-15, invalidate engine sem/request/ack/address ranges for engines 0-17, page-table base/start/end registers, MC VM aperture/framebuffer/AGP/HBM registers, and TLB controls.
- Shader stage and compute programming registers: PS/VS/ES/GS/HS/LS program address/resource registers, 32 user-data registers for several stages, common shader user-data registers, and initial compute dispatch dimensions, program address, resource, VMID, resource limits, and static thread-management registers.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by other driver code to calculate MMIO addresses.

The typical consuming flow is:

1. GC 9.1 driver code includes this offset header and, when field access is needed, the matching `gc_9_1_sh_mask.h` header.
2. SOC15 helper macros receive a symbolic register name such as `mmCP_ME_CNTL` or `mmGB_ADDR_CONFIG`.
3. Token-pasting/register-address helpers combine the IP block, instance, `mm<REGISTER>`, and `mm<REGISTER>_BASE_IDX` values to derive the final MMIO address.
4. Runtime code then calls read/write/update helpers or golden-register programming helpers against that computed address.

This chunk therefore affects runtime control only indirectly. Any wrong offset or base index can cause later initialization, reset, command submission, VM invalidation, shader setup, cache programming, or power/debug code to read or write a different hardware register than intended.

## State And Data Effects

- The chunk has no mutable C state and performs no direct reads or writes.
- Its constants describe hardware register state that consumers may read or mutate through MMIO.
- Visible state domains include global graphics reset/status, command processor rings and queues, geometry and primitive pipeline controls, shader program/user-data state, wavefront/debug/thread-trace state, texture/cache coherency controls, render backend tiling/backend configuration, VM context and invalidation state, memory aperture ranges, error/EDC counters, and compute dispatch state.
- Offset aliases are intentional in several places and represent hardware decode views rather than independent storage. Examples visible in this range include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both at `0x01c0`, many SQ instruction-category aliases at `0x037f`, multiple SQ thread-trace word formats at `0x03b0`/`0x03b1`, and WREXEC/thread-trace second-word aliases at `0x03b1`.
- All base indices in the visible range are `0`, so this chunk assumes the relevant GC 9.1 registers are addressed through the first generated base segment for these decoder blocks.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c` directly includes `gc/gc_9_1_offset.h`; in the inspected opening of that file the include sits beside MP and SDMA offset headers used by SOC15 register access.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` contains GC 9.1 golden-setting tables and runtime register programming that use many `mm...` names defined by GC offset headers, including several visible in this chunk such as CB/DB/GB/IA/PA/RMI/TA/TCP/TD/VGT/WD registers.
- The matching field definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`, which supplies masks and shifts for fields in many registers whose offsets are defined here.
- Register access depends on AMDGPU/SOC15 helpers such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_RLC`, and `soc15_program_register_sequence`.
- Neighbor generated GC headers such as `gc_9_0_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_1_offset.h`, and later GC 10/11/12 offset headers provide related but ASIC-specific register maps. Names can match across ASIC generations while numeric offsets differ, so consumers must include the correct header for the selected IP version.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-value change can silently redirect MMIO to an unrelated graphics-core register.
- Each visible offset macro should keep its exact companion `*_BASE_IDX` macro. Token-pasting users rely on the naming convention, not just the numeric values.
- Shared numeric offsets must not be treated as duplicate-definition bugs without hardware context. SQ instruction decode aliases, thread-trace word format aliases, and command processor ring aliases are visible intentional overlaps.
- The generated block comments are important context for reviewers and regeneration checks, but the compiler sees only macros. Moving a macro to the wrong block may not break compilation while still making manual auditing harder.
- All visible `*_BASE_IDX` values are `0`; introducing a nonzero base index would change absolute address calculation and should be validated against the generated ASIC register database.
- Many visible registers are low-level reset, VM, cache, trap, and shader dispatch controls. Incorrect downstream writes can hang command submission, corrupt VM invalidation, break firmware handoff, or produce hard-to-debug GPU faults.
- This chunk opens the include guard but does not close it. The requested range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `gc_9_1_offset.h` after line 2516 continues the `gc_shdec` block, starting with `mmCOMPUTE_RESTART_X` on line 2517, and later contains additional compute, CP ring, RLC, SDMA-facing, and other GC register offsets plus the closing `#endif`.
- Field-level meanings are outside this chunk and require `gc_9_1_sh_mask.h` or the hardware register specification.
- Absolute MMIO addresses cannot be resolved from this chunk alone because the generated SOC15 base-address tables and helper macro expansions are outside the file.
- Some dependencies visible through consumer code reference macros that are outside this requested line range, such as `mmCP_RB0_RPTR_ADDR`, `mmCP_RB0_RPTR_ADDR_HI`, `mmCP_MEC1_F32_INT_DIS`, `mmCP_MEC2_F32_INT_DIS`, and later RLC/CP registers.
- The authoritative generator or source register database is not present in this chunk, so the reason for register gaps, aliases, and block ordering must be verified externally during any regeneration or manual edit.


### chunk_be9374a16d52_0002 lines 2517-4993

# Chunk Research: chunk_be9374a16d52_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 2517-4993

## Scope

This chunk is a generated AMD GC 9.1 register-offset header slice. It contains only C preprocessor constants and address-block comments: 2,433 `#define` lines in the requested range, plus generated `// addressBlock` and `// base address` markers. There are no functions, types, executable statements, includes, or conditionals.

The range starts inside an already-open compute register group with `mmCOMPUTE_RESTART_X`. The address-block comment for this compute group is before the requested range. It then covers full generated address blocks from `gc_cppdec` through `gc_gfxdec0`, starts `gc_gfxudec`, and ends at `mmCP_DMA_PFP_SRC_ADDR` without the paired `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`, which appears immediately after the range.

## APIs And Data Contract

The API surface is the set of `mm*` register-offset macros and their `*_BASE_IDX` companions. Consumers pass these names to SOC15 register helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and offset variants. The helper contract is textual and numeric:

- `mmREGISTER` gives the register's dword offset inside a generated hardware address block.
- `mmREGISTER_BASE_IDX` selects the base index into `adev->reg_offset[ip##_HWIP][inst][base_idx]`.
- The effective MMIO address used by SOC15 helpers is `adev->reg_offset[GC_HWIP][inst][mmREGISTER_BASE_IDX] + mmREGISTER`.

Most macros in the first half of this chunk have `_BASE_IDX 0`. The `gc_gfxdec0` and visible `gc_gfxudec` definitions use `_BASE_IDX 1`, so preserving the register/base-index pairing is part of the ABI.

The chunk includes intentional alias definitions where different software names map to the same offset. Visible examples include `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_RB0_CNTL`/`mmCP_RB_CNTL`, `mmCP_RINGID`/`mmCP_PIPEID`, `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, and several `mmCP_ME_*` aliases for atomic pre-op registers. These aliases likely preserve compatibility across command-processor naming schemes and should not be deduplicated mechanically.

## Register Blocks Covered

- Compute tail, lines 2517-2570: restart X/Y/Z, thread trace enable, dispatch and threadgroup IDs, relaunch, wave restore address, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, and `COMPUTE_NOWHERE`.
- `gc_cppdec`, base `0xc080`, lines 2575-2886: command processor debug/DFY registers; CPG/CPC/CPF UTCL1 controls; ring-buffer base, control, read/write pointers, priorities, VMID, interrupts, fatal/error status; ME/MEC microcode and queue state; MQD/HQD controls; ATC/VMID status; performance, queue, and CP status registers.
- `gc_cppdec2`, base `0xc600`, lines 2891-2928: scheduler doorbell controls, doorbell clear, graphics MQD base/control, ring-buffer status, UTCL1 status, soft reset, and CPC graphics control.
- `gc_spipdec`, base `0xc700`, lines 2933-3028: SPI arbitration, work-cycle-limit percentages, launch controls, LDS counters, debug/status fields, temporary-ring sizing, wave/PS input control, and SPI performance counters.
- `gc_cpphqddec`, base `0xc800`, lines 3033-3162: HQD graphics and pipe-queue state, queue base/addressing, RPTR/WPTR, doorbell, EOP, dequeue, semaphores, message controls, and HQD performance/debug registers.
- `gc_didtdec`, base `0xca00`, lines 3167-3170: DIDT indirect index/data registers.
- `gc_gccacdec`, base `0xca10`, lines 3175-3222: GC clock/activity controls, CAC controls, EDC configuration, and SE/GC CAC indirect index/data registers.
- `gc_tcpdec`, base `0xca80`, lines 3227-3268: TCP watchpoint address/count/control registers, EDC counters, ATC error status, and TCP performance counters.
- `gc_gdspdec`, base `0xcc00`, lines 3273-3508: GDS VMID base/size and GWS/OA allocation registers for VMIDs, ordered-wave controls, GDS debug/performance registers, and GDS context-switch counters.
- `gc_rasdec`, base `0xce00`, lines 3513-3568: RAS signature control, seeds, masks, U/V line controls, and per-block signatures for TA, TD, TCP, SPI, SQ, SX, DB, PA, SC, CB, BCI, and related graphics blocks.
- `gc_gfxdec0`, base `0x28000`, lines 3573-4760: graphics context/state registers for DB, PA, VGT, SPI, SX, CB, IA, WD, TA, coherency destinations, context controls, shader formats, scissor/viewport/window state, blend/color/depth state, streamout, NGG mode, and per-render-target color/DCC/base registers.
- `gc_gfxudec`, base `0x30000`, lines 4765-4993: beginning of user/context CP registers, including EOP done/fence data, pipe statistics counters, scratch registers, append/atomic/GDS atomic pre-op registers, semaphore/coherency registers, CP DMA ME registers, and the first PFP DMA source-address macro.

## Control Flow

There is no local control flow. Runtime behavior is created outside this header when AMDGPU code includes the file and uses one of these constants in a register access macro or packet-building path.

The typical external flow is:

1. Driver code selects the GC hardware IP and instance.
2. A SOC15 helper token-pastes or receives an `mm*` register macro.
3. The helper adds the macro's offset to the base selected by its `*_BASE_IDX`.
4. The driver reads, writes, polls, or emits a packet that targets the resulting hardware register.
5. Hardware state changes in the command processor, compute queue, shader, GDS, RAS, DB/CB/PA/VGT/SPI/SX, or CP DMA block.

This header does not encode ordering, polling, reset, clocking, power, context-save, interrupt, or error-recovery sequences. Those policies must come from consumers and hardware programming guides.

## State And Semantics

The state represented here is hardware register layout, not software storage. Each macro is a compile-time name for a GC 9.1 register offset, and each `_BASE_IDX` selects which GC base aperture should be used for that register.

Visible semantic groups include:

- Compute dispatch state: restart coordinates, dispatch IDs, threadgroup IDs, relaunch, wave restore addresses, and shader user-data registers.
- Command processor state: ring buffers, queues, HQDs, MQDs, doorbells, VMIDs, interrupts, ME/MEC/PFP status, EOP/fence signaling, DMA, atomics, semaphore waits/signals, coherency controls, and scratch registers.
- Shader and frontend state: SPI wave/input controls, VGT primitive/tessellation/NGG state, IA/WD enhancements, and PA viewport/scissor/rasterization state.
- Memory and shared-data state: GDS VMID allocation, GWS/OA state, TCP watchpoints, cache/coherency destination bases, and color/depth buffer base registers.
- Render backend state: DB depth/stencil/HTILE controls and CB render-target, DCC, FMASK/CMASK, blend, clear, and color-info registers.
- Reliability and debug state: RAS signatures, EDC/CAC controls, debug status, performance counters, and block-specific counter controls.

Many names imply side effects if written by consumers, especially reset, queue active, dequeue, doorbell, semaphore, atomic, CP DMA command, coherency, interrupt, and render-target base/control registers. This chunk provides only the address constants; access permissions, sticky status behavior, write-one-to-clear behavior, and required synchronization are not represented.

## Dependencies

This chunk depends on the surrounding header for the include guard, license header, and earlier/later generated register groups. The first visible compute registers rely on the previous chunk for their address-block context. The final visible `mmCP_DMA_PFP_SRC_ADDR` relies on the next chunk for its `_BASE_IDX` companion.

Consumers depend on AMDGPU SOC15 infrastructure, especially the register access macros in `soc15_common.h` that combine `reg##_BASE_IDX` and `reg`. The only direct include of this GC 9.1 offset header visible in this repository slice is `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, while closely related GC 9.x offset headers are used by graphics and KFD code through the same SOC15 register-access pattern.

Correct use also depends on matching generated headers for this ASIC family:

- shift/mask headers define bit fields for many of these registers;
- default headers define reset/default values;
- `adev->reg_offset` initialization provides runtime base addresses for `GC_HWIP` and each base index;
- command submission and packet-building code must use register offsets in the expected units.

## Risks And Invariants

- The chunk is not semantically standalone. It begins after the compute block has already started and ends before `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`.
- Every usable SOC15 register macro needs a matching and correct `_BASE_IDX`. A missing or wrong base index can target the wrong MMIO aperture even if the offset value is correct.
- `BASE_IDX` changes from `0` to `1` at `gc_gfxdec0`/`gc_gfxudec`. Bulk transforms that assume one base index for the whole range would corrupt address calculation.
- Alias macros with identical offsets are intentional API compatibility points. Removing or renaming them can break consumers that use the alternate semantic name.
- The file is generated hardware metadata. Manual edits can silently redirect register reads/writes and are hard to catch unless affected consumer code compiles and runs on matching GC 9.1 hardware.
- Register names expose hazardous side effects, including ring pointer updates, queue activation/dequeue, doorbells, atomics, CP DMA commands, coherency operations, resets, and interrupt controls. This header does not protect consumers from writing those registers at the wrong time.
- Some registers are naturally paired or indexed, such as low/high address pairs, VMID arrays, per-color-target CB registers, per-counter lo/hi pairs, and GDS VMID entries. This chunk does not enforce paired writes, atomicity, alignment, or loop bounds.
- The `gc_gfxdec0` block contains dense graphics context state. Context save/restore, shadowing, SR-IOV/RLC-mediated access, and packet ordering constraints are all external to this chunk.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the address-block comment and earlier compute register definitions that precede `mmCOMPUTE_RESTART_X`.
- The next chunk is needed for `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX` and the rest of the PFP DMA, command-buffer, and later `gc_gfxudec` definitions.
- Bitfield meanings for the registers in this chunk require the matching GC 9.1 shift/mask header; this offset header only names register addresses.
- Default/reset values require the matching GC 9.1 default header.
- Runtime base-address population for `GC_HWIP` and base indices `0` and `1` is outside this file.
- Consumer sequencing for CP queues, HQD/MQD setup, doorbells, GDS allocation, render backend state, RAS signatures, CP DMA, atomics, and coherency operations is outside the requested range.


### chunk_61f61eaf9a42_0003 lines 4994-7475

# Chunk Research: chunk_61f61eaf9a42_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 4994-7475

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are introduced inside this range.

The slice defines 2,422 `#define` entries. Most visible direct-register macros use the generated `mmREGISTER` and `mmREGISTER_BASE_IDX` pattern, where the first macro is the register offset token and the paired `_BASE_IDX` macro selects the SOC15 register base index. The later indirect-register groups use `ixREGISTER` names and do not carry `_BASE_IDX` companions because they are addressed through an indirect index/data aperture.

The range begins inside the `gc_gfxudec` address block that started earlier in the file and ends inside the `didtind` indirect block, so both boundaries are intentionally incomplete at chunk scope.

## APIs And Data Defined

The preexisting `gc_gfxudec` block, with base address `0x30000`, continues from line 4994 through line 5372. The chunk-local start is the `_BASE_IDX` companion for `mmCP_DMA_PFP_SRC_ADDR`; the address macro itself is on the previous line outside this chunk. Visible `gc_gfxudec` register families include command processor DMA, IB/ring offsets, CE and ME coherency registers, completion status, indirect draw/dispatch/index/GDS backup addresses, RLC GPM performance counts, `GRBM_GFX_INDEX`, VGT draw/streamout/tessellation controls, WD/IA/SQ/SPI/TA/TCP/SQC/SX/PA/DB/CB/GDS graphics-pipeline state, and the first SPI configuration registers.

The `gc_perfddec` block starts at line 5375 with base address `0x34000` and defines 390 counter result macros. It covers low/high counter result pairs for CPG, CPC, CPF, RLC, SQ, SPI, GRBM, GRBM_SE, TCC, TCP, TD, TA, GDS, VGT, PA, SC, SX, DB, CB, ATC, MC VM L2, TCA, and RMI units. These are result/readback offsets rather than selector/control offsets.

Two small UTCL2/VM performance readback blocks follow: `gc_utcl2_atcl2pfcntrdec` at line 5769, base `0x35400`, defines `mmATC_L2_PERFCOUNTER_LO/HI`; `gc_utcl2_vml2prdec` at line 5777, base `0x35420`, defines `mmMC_VM_L2_PERFCOUNTER_LO/HI`.

The `gc_perfsdec` block starts at line 5785 with base address `0x36000` and defines 362 performance-selector and performance-control macros. It mirrors many of the result families in `gc_perfddec` with `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_PERF_COUNTER_CNTL`, `*_PERFCOUNTER*_CFG`, and related control registers for CPG, CPC, CPF, RLC, SQ, SPI, GRBM, TCC, TCP, TD, TA, GDS, VGT, PA, SC, SX, DB, CB, ATC, MC VM L2, TCA, and RMI.

The `gc_utcl2_atcl2pfcntldec` block at line 6151, base `0x37500`, defines ATC L2 performance counter configuration registers and result-control. The `gc_utcl2_vml2pldec` block at line 6161, base `0x37530`, defines eight MC VM L2 performance counter configuration registers plus result-control.

The `gc_rlcpdec` block starts at line 6183 with base address `0x3b000` and defines 336 RLC-related macros. It covers RLC control/status/safe mode, SMU/RLC response, firmware and ucode loading windows, RLC/CP/ME/PFP jump tables and save/restore controls, clear-state and shadow areas, SRAM and cache controls, performance monitor controls, queue and global control, GPU IOV interrupt/status registers, and debug/status helpers.

The `gc_pwrdec` block starts at line 6523 with base address `0x3c000` and defines 278 power/clock-gating macros. It includes `CGTS_*` control/status registers for shader arrays, CUs, TCC, TCP, DB, CB, PA, SPI, SQ, TA, TD, VGT, WD, GDS, and RLC-related blocks, plus many `CGTT_*_CLK_CTRL` and `*_SCLK_CTRL` clock-control entries.

The `gc_ea_pwrdec` block at line 6805, also base `0x3c000`, defines `mmGCEA_CGTT_CLK_CTRL` and its base index. The `gc_utcl2_vmsharedhvdec` block at line 6811, base `0x3ea00`, defines 122 virtualization-facing VM macros: per-VF framebuffer size/offset registers for VF0 through VF15, aggregate VM aperture registers, and per-VF `VM_CONTEXT*_CNTL2` and `VM_PCIE_ATS_CNTL` registers. It also includes `mmUTCL2_CGTT_CLK_CTRL`.

The `gc_hypdec` block starts at line 6937 with base address `0x3e000` and defines 138 hypervisor-oriented CP/RLC macros. Several aliases intentionally share offsets, such as `mmCP_HYP_PFP_UCODE_ADDR` and `mmCP_PFP_UCODE_ADDR` at `0x5814`, and ME RAM read/write address aliases at `0x5816`. The block covers CP PFP/ME ucode address/data windows, MEC/RS64 ucode windows, interrupt and queue controls, pipe stat selection, queue reset controls, RLC GPU IOV controls, VF/PF queue windows, and SDMA busy status.

The `gccacind` indirect block starts at line 7079 with base address `0x0` and defines 212 `ixGC_CAC_*` macros. These describe GC current/activity counter indirect indices: global control and override registers, per-block CAC weights, per-block accumulators, and override registers for CP, DB, GDS, IA, LDS, PA, RLC, SC, SPI, SQ, SX, TA, TCP, TD, TCA/TCC, VGT, WD, UTCL1, and UTCL2 walker groups.

The `secacind` indirect block at line 7295 defines the three SE CAC indirect indices `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`. The `sqind` indirect block at line 7302 defines 42 SQ debug/wavefront indices, including local debug status, wave mode/status/trap state, wave hardware ID, GPR/LDS allocation, PC and instruction words, IB debug/flush state, TTMP0 through TTMP15, M0, EXEC low/high, and several interrupt-word aliases that all map to `0x20c0`.

The `didtind` indirect block begins at line 7348 and is incomplete in this chunk. Visible `ixDIDT_*` macros cover SQ, DB, TD, TCP, and DBR control groups through `ixDIDT_DBR_EDC_ROLLING_POWER_DELTA`. Each group follows a repeated pattern of CTRL0/1/2/3, stall control, tuning control, auto-release control, stall patterns, weight groups, EDC control/threshold/status/delay/overflow, and rolling power delta.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution after consumers include this header.

Typical consuming flow is:

1. A GC 9.1 source file includes `gc/gc_9_1_offset.h`.
2. Driver code passes a visible `mm...` macro to SOC15 MMIO helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, or `WREG32_SOC15`, with the matching `_BASE_IDX` macro available to generated helper expressions.
3. Driver code passes a visible `ix...` macro to an indirect register helper for GC CAC, SE CAC, SQ, DIDT, or similar indirect spaces.
4. Bit layout comes from matching shader-mask headers, while this chunk supplies the register index or offset token.

Some control-relevant hardware domains are visible even though this file has no branches: CP DMA and indirect buffer setup, RLC enable/safe-mode/firmware controls, performance counter selector/result routing, virtualization per-VF VM control, hypervisor queue controls, clock gating, CAC accounting, SQ wave debug access, and DIDT power-throttling controls.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable GPU hardware state and readback windows.

Direct `mm...` macros in this range identify SOC15 GC register offsets for command submission, graphics pipeline state, performance counters, RLC firmware/state save/restore, power and clock gating, virtualization, and hypervisor queue management. Incorrect values would cause a consumer to access the wrong hardware register.

Indirect `ix...` macros identify indices inside indirect register spaces. These are especially sensitive to the matching index/data aperture selected by the caller: a GC CAC index must be used with a GC CAC indirect access path, SQ wave indices with SQ indirect debug access, and DIDT indices with DIDT access helpers.

`_BASE_IDX` macros are all visible as `1` in this range for direct `mm...` registers. Consumers that construct SOC15 offsets rely on these paired base-index macros as part of the generated register API.

## Dependencies

The header-level dependency is the file include guard and license block outside this chunk. The previous visible address block context is `gc_gfxudec`, base address `0x30000`, which starts at line 4763.

The only direct C include found in the local tree for this exact header is `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, which includes `gc/gc_9_1_offset.h` alongside MP 10.0 and SDMA 4.1 offset headers. In the inspected file, no chunk-local GC macro names were referenced directly; the include appears to provide ASIC register namespace availability for the PSP v10.0 implementation.

Other generation-shared AMDGPU and power-management code uses same-spelled register APIs, such as `mmRLC_CNTL`, `mmCGTS_SM_CTRL_REG`, `ixGC_CAC_CNTL`, and `ixDIDT_SQ_CTRL0`, but those call sites may bind to different generation headers depending on the compilation unit. The offset macros in this chunk must be interpreted as GC 9.1-specific values, not as universal addresses.

Bitfield dependencies live in matching `*_sh_mask.h` headers, for example masks/shifts for `RLC_CNTL` or `DIDT_SQ_CTRL0`. Default reset values live in matching `*_default.h` headers. This chunk does not define masks, shifts, defaults, access widths, or side-effect semantics.

Common register-access dependencies include AMDGPU SOC15 register helpers for `mm...` direct registers and indirect access helpers for `ix...` registers. The macro spelling is part of the generated ABI because token-pasting helpers and register tables commonly depend on exact names.

## Risks And Invariants

Exact numeric fidelity is the primary invariant. A single wrong offset or index can silently redirect MMIO or indirect accesses to unrelated GPU state.

The paired `mmREGISTER` and `mmREGISTER_BASE_IDX` naming convention must remain aligned. This chunk starts with an orphaned `_BASE_IDX` companion because the matching `mmCP_DMA_PFP_SRC_ADDR` macro is on line 4993 outside the requested range; chunk-local validation must not treat that as a header defect.

Repeated families must remain in order and preserve suffixes. Examples include performance counter low/high pairs, per-counter selector/config blocks, per-VF VM controls, repeated CU/TCC/clock-gating controls, SQ TTMP registers, and DIDT unit groups. Reordering or renaming can compile while breaking generated tables or hardware programming assumptions.

Alias offsets are intentional in several places. SQ interrupt-word aliases all map to `0x20c0`, and the hypervisor CP block has multiple public names for shared ucode/RAM address and data windows. Deduplication would remove meaningful API names.

Indirect register indices are not interchangeable across blocks even when numeric values overlap. `ixGC_CAC_CNTL`, `ixSE_CAC_CNTL`, and `ixDIDT_SQ_CTRL0` all use index `0x0000` in different indirect spaces.

This is generated hardware contract data. Manual edits risk divergence from the authoritative register database, matching mask/default headers, and similar GC 9.x headers.

## Unresolved Cross-Chunk References

Line 4994 is `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`; the corresponding `mmCP_DMA_PFP_SRC_ADDR` definition is line 4993, just before this chunk.

Lines before 4994 contain the beginning of the `gc_gfxudec` block, including the address-block comment and earlier CP, GDS, VGT, SPI, SQ, PA, DB, CB, and related register definitions.

The `didtind` block continues after line 7475 with `ixDIDT_SQ_STALL_EVENT_COUNTER`, `ixDIDT_DB_STALL_EVENT_COUNTER`, `ixDIDT_TD_STALL_EVENT_COUNTER`, `ixDIDT_TCP_STALL_EVENT_COUNTER`, and `ixDIDT_DBR_STALL_EVENT_COUNTER`, followed by the header's closing `#endif`.

The actual register field masks, reset defaults, access helper implementations, and hardware programming call sites are outside this chunk. Absolute MMIO behavior also depends on SOC15 base-address handling outside this header, even though address-block comments provide block base hints.


### chunk_44010723fd04_0004 lines 7476-7483

# Chunk Research: chunk_44010723fd04_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 7476-7483

## Scope

This chunk is the tail of the GC 9.1 register-offset header. It contains five `#define` macros for DIDT stall-event counter indirect-register indexes, followed by blank lines and the closing `#endif` for the `_gc_9_1_OFFSET_HEADER` include guard.

There are no functions, structs, enums, inline helpers, or executable statements in this range.

## APIs And Exports

The exported API surface is a set of C preprocessor constants:

- `ixDIDT_SQ_STALL_EVENT_COUNTER` = `0x00a0`
- `ixDIDT_DB_STALL_EVENT_COUNTER` = `0x00a1`
- `ixDIDT_TD_STALL_EVENT_COUNTER` = `0x00a2`
- `ixDIDT_TCP_STALL_EVENT_COUNTER` = `0x00a3`
- `ixDIDT_DBR_STALL_EVENT_COUNTER` = `0x00a4`

These names expose GC 9.1 DIDT counter register offsets for five graphics clients: SQ, DB, TD, TCP, and DBR. As `ix*` symbols, they belong to the indirect register namespace used by AMD GPU generated headers rather than normal MMIO `mm*` offsets.

## Control Flow

There is no runtime control flow. The macros are compile-time substitutions. The only preprocessor control-flow element visible in this chunk is the final `#endif`, which closes the header guard opened near the top of the file.

The constant ordering is sequential and client-oriented:

1. Shader Queue (`SQ`) counter at `0x00a0`.
2. Depth Block (`DB`) counter at `0x00a1`.
3. Texture/Data (`TD`) counter at `0x00a2`.
4. Texture Cache Processor (`TCP`) counter at `0x00a3`.
5. DBR counter at `0x00a4`.

## State And Data Semantics

The chunk represents immutable ASIC register metadata, not live state. The live state is in hardware counters addressed by these indirect offsets. Companion mask headers for nearby ASIC generations show the corresponding `DIDT_*_STALL_EVENT_COUNTER` field as a full 32-bit counter field starting at bit 0, so these macros should be treated as addresses or indexes for reading counter values rather than bit masks or reset values.

The contiguous values imply that the five DIDT clients share a compact counter register block. The prior lines in the same file contain DIDT DBR EDC status, delay, overflow, and rolling power delta offsets, so this chunk completes the DIDT indirect-address block and the file.

## Dependencies

This chunk depends on file-level context outside the requested range:

- The include guard `_gc_9_1_OFFSET_HEADER` starts near the top of `gc_9_1_offset.h`; line 7483 closes it.
- Earlier chunks define the rest of the GC 9.1 offset namespace, including related DIDT control and status registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c` includes `gc/gc_9_1_offset.h`, so these symbols are available to that compilation unit.
- Companion headers such as `gc_9_1_sh_mask.h` and adjacent-generation headers provide bitfield masks and reset/default values for related DIDT registers.

Search results show identical offset values for these five counter macros in other GC 9.x offset headers, while GC 10.x headers move the first four counters to `0x00c0` through `0x00c3` and omit the DBR counter in the sampled headers. Consumers must keep ASIC-specific header selection correct.

## Risks

The main risk is treating these generated hardware offsets as ordinary software constants that can be renamed, deduplicated, or normalized across ASIC generations. The same macro names can map to different numeric offsets in other GC generations, and DBR coverage differs in later sampled headers.

Because these are indirect register indexes, using the wrong access path or mixing them with `mm*` direct MMIO offsets would produce incorrect hardware access. A caller also needs the matching DIDT field masks from the appropriate `gc_9_1_sh_mask.h`-style header if it decodes counter values.

The final `#endif` is structurally important. Removing or moving it would break the header guard and affect all inclusions of this oversized generated header.

## Unresolved Cross-Chunk References

- The opening include guard, license, and file-level naming conventions are outside this chunk.
- The rest of the DIDT register block, including control registers that clear stall-event counters, is defined in earlier chunks.
- The exact runtime read/write paths for these counters are not visible here. A merged file or subsystem report should connect these offsets to any indirect register access helpers and to power-management or diagnostics code that reads DIDT stall counters.
- Hardware-level meanings of the SQ, DB, TD, TCP, and DBR stall events require companion mask/default chunks or AMD register documentation.

