# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_762fc158fe3c_0001: lines 1-5195
- chunk_9054e273c307_0002: lines 5196-7850

## Synthesized Findings

### chunk_762fc158fe3c_0001 lines 1-5195

# Chunk Research: chunk_762fc158fe3c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`
Line range: 1-5195

## Scope

This chunk is the opening slice of the generated GMC 8.2 register bitfield header. It contains the AMD MIT-style license, opens the `GMC_8_2_SH_MASK_H` include guard, and defines `*_MASK` and `*__SHIFT` preprocessor constants for memory-controller, hub, VM, XPB, and XBAR registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, includes, or executable statements. The visible definitions cover complete early GMC blocks through most of `MC_XBAR_ARB_MAX_BURST`; the chunk stops on `MC_XBAR_ARB_MAX_BURST__WR_PORT2_MASK`, with that field's shift and the remaining fields continuing after line 5195.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The mask macros encode the register bit mask for a field, while the shift macros encode the least-significant bit position used by register packing/unpacking helpers.
- Lines 1-5195 contain 5,170 `#define` directives, including the include guard. Most field definitions are emitted as mask/shift pairs; the count is odd because line 5195 is a mask whose matching shift is outside this chunk.
- Numeric values are 32-bit bitfield constants, commonly single-bit flags, packed byte/nibble fields, or full-register masks such as `0xffffffff`.
- Naming is part of the compile-time API. Consumers reference these macros directly or through token-pasting register-list macros.

Major visible register families include:

- `MC_ARB_*`: memory-controller arbitration configuration, atomic/snoop groups, aging, return credits, GECC/ECC status and debug, GRUB priority/realtime policy, RTT training/debug, CAC, DRAM timing, watermarks, refresh, power management, list management, replay, busy status, and burst timing.
- `MC_CITF_*`, `MC_RD_*`, and `MC_WR_*`: client interface controls, credit pools, DAGB delays, read/write traffic-class throttling, group mappings, WTM decrement controls, and performance-monitor result fields.
- `MC_HUB_*`: hub miscellaneous power/clock/status controls, WDP and RDREQ status/control/credit/watermark blocks, global/bypass paths, idle and atomic idle status, and repeated per-client RDREQ/WDP/WRRET definitions for MCDW/MCDX/MCDY/MCDZ/MCDS/MCDT/MCDU/MCDV, SIP, SDMA, HDP, RLC, SEM, VCE/VCEU, UMC, UVD, DMIF, MCIF, VMC, ACP, SAMMSP, VP8, ISP, XDMA/XDMAM, IH, XDP, SH, and SMU paths.
- `MC_RPB_*`: request path buffer configuration, interface controls, arbitration/switching, CID queues, performance counter controls/status, and TCI controls.
- `MC_SHARED_*` and `MC_VM_*`: shared channel maps/remaps, virtual-function and reset controls, active function ID, framebuffer/AGP/system aperture locations, VM DC write hit regions, L1 TLB debug/status, and L2 arbiter credit fields.
- `MC_XPB_*`: cross-partition bridge router source apertures, destination maps, CLG configuration blocks, loopback address, uncorrectable thresholds, write-combine buffer status/config, peer-to-peer BAR maps and deltas, peer system BARs, clock gating, interface status/config, pipe status, sub-control, sticky status, and performance knobs.
- `MC_XBAR_*`: crossbar address decoding, remote flag, write/read request credits, read/write return credits, priority return credits, channel tri-remap, two-channel selection, arbitration flags, and the beginning of max-burst port fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMDGPU and display code when building register tables or programming MMIO registers.

The typical consuming flow is:

1. A C file includes `gmc/gmc_8_2_sh_mask.h` alongside the matching offset header, such as `gmc_8_2_d.h` or local display register-list headers.
2. Register table macros store a register offset plus selected mask/shift values in per-block tables.
3. MMIO helper code reads a register, clears bits with `<FIELD>_MASK`, packs a value using `<FIELD>__SHIFT`, and writes the updated value back.
4. Status paths reverse that process by masking and shifting a register value into a decoded field.

Within this chunk, direct visible consumers include the DCE100/DCE110 display resource tables, which use `MC_HUB_RDREQ_DMIF_LIMIT__ENABLE__SHIFT` and `MC_HUB_RDREQ_DMIF_LIMIT__ENABLE_MASK` to initialize memory-input DMIF limit field metadata.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout. Consumers use them to modify memory-controller and hub hardware state through MMIO.
- Affected hardware state includes memory-channel write/read enablement, arbitration policy, urgent/promote/realtime scheduling, ECC/GECC status clear and debug injection, refresh and power-management behavior, traffic credits and watermarks, hub RDREQ/WDP/WRRET routing, VM aperture/TLB state, virtual function controls, XPB peer/P2P routing, and crossbar credits/arbitration.
- Status masks expose observable state such as busy, idle, outstanding request, error/deadlock warning, availability, FIFO/fullness, sticky, and ECC status bits.
- Because mask and shift constants are paired externally by name, a mismatch between one field's mask and another field's shift can corrupt unrelated bits while compiling cleanly.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c`.
- The matching register-address dependency is the GMC 8.2 offset/definition header family under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/`, especially headers that define `mm<REGISTER>` names used with these field masks.
- Display consumers combine this header with DCE/DCE11 register-list macros and register helper infrastructure to fill `dce_mem_input_shift` and `dce_mem_input_mask` tables.
- AMDGPU consumers combine these constants with SRBM/MMIO register access helpers in the gfx and virtualization code paths.
- Neighbor generated headers such as `gmc_8_1_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_7_0_sh_mask.h`, and `gmc_6_0_sh_mask.h` define related ASIC revisions but are separate hardware contracts.

## Risks And Invariants

- Exact generated bit layout is the main invariant. Changing one mask or shift can silently direct later read-modify-write logic to the wrong bits.
- Mask/shift pairs must remain paired by exact register and field name. This chunk intentionally ends with an incomplete pair: `MC_XBAR_ARB_MAX_BURST__WR_PORT2_MASK` at line 5195 has its `__SHIFT` on line 5196 outside the requested range.
- The include guard opens in this chunk and closes later in the file, so lines 1-5195 are not a standalone complete header.
- Repeated per-client blocks are intentionally similar but not always identical. For example some VCE/UMC/UVD fields add `VM_BYPASS`, ACP/ISP blocks add priority/stall-filter fields, and MCD channel blocks use credit layouts distinct from generic clients.
- Many fields are hardware status or clear bits, including ECC/GECC clear bits and sticky/status bits. A bad mask in write-one-to-clear or status-clear logic could clear the wrong condition.
- Reserved/debug fields such as `DEBUG_RSV`, `RSVD*`, and `TBD_FIELD` are still part of the generated API; treating them as free space would be unsafe without hardware documentation.
- Full-width and high-bit masks rely on unsigned 32-bit handling by consumers. Signed intermediate types or narrow casts could mishandle masks such as `0x80000000` or `0xffffffff`.
- Manual edits are high risk because this is generated hardware register data. Regeneration from the authoritative register database is safer than hand-editing unless a hardware erratum explicitly requires a local correction.

## Unresolved Cross-Chunk References

- The rest of `gmc_8_2_sh_mask.h` after line 5195 contains the missing `MC_XBAR_ARB_MAX_BURST__WR_PORT2__SHIFT`, `WR_PORT3` mask/shift, additional XBAR FIFO/remote/performance/debug fields, later GMC definitions, and the closing include guard.
- Absolute register offsets are not defined in this chunk. They require the matching GMC 8.2 address headers and local `mm<REGISTER>` register-list context.
- Runtime behavior is outside this header in AMDGPU gfx/virtualization code and display DCE/DCE11 memory-input, compressor, and resource implementations.
- The generator source or hardware register database that explains ordering, reserved fields, and ASIC-specific differences is not visible here.
- Cross-ASIC equivalence cannot be assumed from similarly named fields in `gmc_8_1_sh_mask.h`, `gmc_7_1_sh_mask.h`, or older headers; confirming compatibility requires the corresponding ASIC code paths or register database.


### chunk_9054e273c307_0002 lines 5196-7850

# Chunk Research: chunk_9054e273c307_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`  
Line range: 5196-7850

## Scope

This chunk is a generated-style AMD GMC 8.2 register bitfield mask header slice. It contains C preprocessor constants only: `<REGISTER>__<FIELD>_MASK`, occasional `..._MASK_MASK` names where the field itself is named `MASK`, and `<REGISTER>__<FIELD>__SHIFT`. There are no functions, structs, enums, storage definitions, loops, branches, or inline helpers in this range.

The range starts inside the `MC_XBAR_ARB_MAX_BURST` register field list at the `WR_PORT2__SHIFT` definition, so the matching `RD_PORT*`, `WR_PORT0`, `WR_PORT1`, and `WR_PORT2_MASK` entries are in the previous chunk. It then covers the end of MC crossbar FIFO monitor fields, multiple memory-controller performance counter groups, ATC/ATS/L1/L2 address translation fields, GMCON power/stutter/control fields, VM/GPUVM context and fault fields, MC VM aperture and MARC relocation fields, memory arbitration and DRAM/fusion fields, MC_GRUB fields, and MCIF writeback buffer-manager fields. The range ends with `MCIF_WB_HVVMID_CONTROL` and the file's closing `#endif`.

There are 2,653 `#define` lines in this chunk: 1,326 mask definitions and 1,327 shift definitions. The extra shift is caused by the chunk's starting boundary, which includes `MC_XBAR_ARB_MAX_BURST__WR_PORT2__SHIFT` but not its matching mask.

## APIs And Register Surface

The public API surface is the macro namespace exported by the header:

- `MC_XBAR_*`: crossbar arbitration maximum burst tail fields, FIFO monitor start/stop thresholds, trigger IDs, monitor IDs, result counters, maximum threshold reporting, and spare full-word fields.
- `MC_CITF_*`, `MC_HUB_*`, `MC_RPB_*`, `MC_MCBVM_*`, `MC_MCDVM_*`, `MC_VM_L2_*`, `MC_ARB_*`, `ATC_*`, `CHUB_ATC_*`, and `MC_GRUB_*` performance counter blocks: common low/high counter words, compare values, counter slot config fields (`PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`), and result controls (`PERF_COUNTER_SELECT`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, `STOP_ALL_ON_SATURATE`).
- `ATC_VM_APERTURE*` and `ATC_ATS_*`: ATC virtual-memory aperture bounds/control, ATS enable/disable and credits, debug/status/fault control, default page values, fault address/status capture, and PASID/VMID mapping visibility.
- `ATC_L2_*` and `ATC_L1*`: ATC L2 cache control/debug/status/data fields, L1 address offset, L1 read/write debug TLB selectors, and L1 read/write status and debug2 TLB fields.
- `GMCON_*`: RENG RAM indexing/data and execution controls, stutter and self-refresh controls, register-save ranges/exclusions, performance monitor controls/results, PGFSM access, masking of busy/handshake sources, low-power target, and debug state.
- `VM_*` and `MC_VM_*`: VM L2 cache controls/status, VM context control and context disable bits, dummy-page and protection fault handling, page-table base/start/end addresses, invalidate request/response bits, PRT apertures/control, fault client IDs, virtual-function framebuffer size/offsets, northbridge MMIO/PCI/TOM registers, and MARC base/relocation/length/control fields.
- `MC_ARB_HARSH_*`, `MC_ARB_GRUB_PRIORITY*`, `MC_FUS_*`, and `MC_CG_DATAPORT`: harsh arbitration group priorities and bandwidth/saturation controls, GRUB read/write priorities for memory clients, DRAM chip-select/base/limit/mode/aperture fields, garlic isochronous/priority/credit controls, garlic write-priority controls, and a full-width clock-gating data port.
- `MC_GRUB_*`: probe map, post-probe delays, probe credits/timeouts, feature toggles, TX credit reserves, TCB indirect index controls, and TCB data low/high words.
- `MCIF_WB_*`: writeback buffer-manager software and VCE controls, current-line/status reporting, pitch, per-buffer status/status2 for buffers 1-4, arbitration, urgency watermarks, debug index/data, per-buffer Y/C base addresses and offsets, and hypervisor VMID default/allowed-mask controls.

Consumers use the macros either directly with bitwise operations or through AMDGPU register-field helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`. Register address macros are not defined here; they come from the companion GMC 8.2 address/header files.

## Control Flow

There is no executable control flow in this chunk. Its operational flow is compile-time substitution:

1. A GMC 8.2 driver source includes the offset/address header and this `*_sh_mask.h` file.
2. Runtime driver code reads or constructs a 32-bit MMIO register value.
3. The driver combines a field value with this chunk's `__SHIFT` and `_MASK` constants, usually through shared helper macros.
4. The resulting value is written to hardware, or a read value is decoded for status, fault, debug, perf, or display writeback handling.

The file order is hardware-block oriented rather than executable. Repeated register families are intentionally parallel layouts across blocks, counter slots, VMIDs, contexts, virtual functions, DRAM channels, arbitration groups, or MCIF writeback buffers.

## State And Invariants

- This chunk defines no mutable C state; it encodes hardware register layout as preprocessor integer literals.
- Each visible field pair is a hardware ABI: the mask and shift must describe the same bit span in the same 32-bit register. A bad value compiles cleanly but misprograms or misdecodes hardware.
- Most fields are 32-bit register subfields. Full-word data/counter/address fields use `0xffffffff` with shift `0x0`; page number and offset fields often use 28-bit or 18-bit masks; many control/status bits are single-bit masks.
- Numbered families such as `ATC_VMID0_PASID_MAPPING` through `ATC_VMID15_PASID_MAPPING`, `VM_INVALIDATE_REQUEST/RESPONSE` domains 0-15, `MC_VM_FB_SIZE_OFFSET_VF0` through `_VF15`, and `MCIF_WB_BUF_1` through `_4` are separate hardware slots and should not be collapsed as duplicate definitions.
- The VM and ATC groups describe state that is live in GPU address translation: page-table depth/block sizing, TLB/cache invalidation, ATS outstanding state, PASID-to-VMID mapping, default page behavior, protection fault capture, and physical/logical page bases.
- The GMCON and MC_GRUB groups expose controls with sequencing implications: stutter/self-refresh gating, PGFSM access, RENG execution, probe credits/delays, priority updates, stalls, and TCB indexed data.
- The MCIF writeback groups expose buffer ownership and synchronization state: software/VCE lock bits, interrupt enable/ack/status, active/next buffer, field/new-content flags, current-line counters, overflow/line/frame errors, pitch, buffer addresses, and VMID filtering.

## Dependencies

- The rest of `gmc_8_2_sh_mask.h` provides the include guard, earlier register fields, and the register groups that precede this chunk. This chunk includes the closing guard line at 7850.
- The matching GMC 8.2 address definitions are required to bind these field layouts to actual MMIO registers, typically from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_d.h` or related generated GMC 8.2 headers.
- AMDGPU/SOC15 register helpers provide the typed usage pattern at runtime. These macros are conventionally consumed by `REG_SET_FIELD()`, `REG_GET_FIELD()`, raw mask/shift expressions, and MMIO read/write helpers.
- The bit layouts depend on AMD GMC 8.2 hardware specifications or generated register metadata that are not present in this chunk. Field names give clues but not full semantic contracts, enumerated values, reset values, or access permissions.
- Similar macro names appear in other ASIC headers such as `gmc_7_0_sh_mask.h` and later DCN/GMC mask headers. Those files are useful for comparison but are not authoritative for GMC 8.2 values.

## Risks

- Manual edits are high risk. This file is effectively generated hardware ABI data; changing a mask or shift can silently affect memory translation, fault handling, arbitration, power management, performance counters, or display writeback.
- The chunk starts mid-register. `MC_XBAR_ARB_MAX_BURST` cannot be fully validated from this range alone because the earlier read/write port masks and shifts are outside the chunk.
- Some names contain doubled `MASK` suffixes, such as `VM_FAULT_CLIENT_ID__MEMORY_CLIENT_MASK_MASK` and `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK`. These appear to be generated from fields whose hardware name includes `MASK`; normalization tools must not "fix" them.
- These untyped macros can be combined with the wrong register address without compiler errors. Register prefix discipline and matching offset headers are the only safeguards.
- Side-effect fields are not documented here. Examples include interrupt ack bits, cache/TLB invalidate controls, power/stutter overrides, PGFSM read/write controls, lock bits, fault-save/default enables, and stall/priority controls.
- Status and debug fields may have read-only, write-one-to-clear, latch, indexed, or privilege semantics that are invisible in this header. Downstream code must derive those rules from register docs or established driver paths.
- Address and size fields use hardware units such as logical/physical page numbers, TOM/MMIO encodings, framebuffer size/offset units, and buffer offsets. The macros do not document unit size, alignment, sign/zero extension, or valid ranges beyond bit width.

## Unresolved Cross-Chunk References

- Lines before 5196 are needed to complete `MC_XBAR_ARB_MAX_BURST` and to understand the immediately preceding crossbar arbitration fields.
- Register address macros and base-index macros are outside this chunk, so this report cannot map each field to an MMIO address.
- Valid field enumerations, reset values, write ordering, and access semantics are not visible and must come from generated enum/default headers, hardware register documentation, or downstream driver code.
- Runtime users are outside the chunk. Important consumers likely include GMC, VM/GFXHUB, power/stutter, performance counter, KFD/VMID/PASID, RAS/debug, and display writeback paths that include the GMC 8.2 generated headers.
- The file closes at line 7850, so there is no next chunk for this file after `MCIF_WB_HVVMID_CONTROL`; however, the semantic meaning of the final HVVMID fields still depends on external VMID and MCIF writeback programming code.

