# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_offset.h

## Purpose
This generated AMDGPU register header defines MMIO register offsets and base-index selectors for VCN 2.0.0 hardware. It maps symbolic `mm...` register names to numeric offsets grouped by hardware address block, allowing driver code to address JPEG decode/encode, JRBC command rings, JMI/LMI memory interfaces, power-gating registers, common interrupt/clock controls, VCN decode core registers, and MMSCH-related non-cacheable address registers.

The file supplies locations only. Field layout is provided by separate shift/mask headers.

## Important APIs/Data Structures
- Include guard: `_vcn_2_0_0_OFFSET_HEADER`.
- Register offset macros: `mm<REGISTER>` expands to a word-style register offset such as `0x0080`, `0x01c0`, or `0x0640`.
- Base-index macros: `mm<REGISTER>_BASE_IDX` selects the address base table entry used by register-access macros. JPEG/JMI/common blocks in the early range use base index `0`; VCN power/decode/non-paged blocks use base index `1`.
- Address-block comments: each group records the hardware block name and base address, including `uvd0_jpegnpdec`, `uvd0_uvd_jpeg_enc_dec`, `uvd0_uvd_jpeg_enc_sclk_dec`, `uvd0_uvd_jrbc_dec`, `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_jmi_dec`, `uvd0_uvd_jpeg_common_dec`, `uvd0_uvd_jpeg_common_sclk_dec`, `uvd0_uvd_pg_dec`, `uvd0_uvddec`, `uvd0_uvdnpdec`, and `uvd0_uvdnp2dec`.
- JPEG decode/encode registers: control, ring base/read/write/size, pitch, tiling surface, address mode/config, GPCOM command/data, interrupts, scratches, engine status, CGC, and soft reset.
- JRBC registers: decode and encode command ring write/read pointers, ring control, indirect-buffer size/status/update, urgent control, preempt command/fence data, scratch, and soft reset/status.
- JMI/LMI registers: VMID selectors, 64-bit BAR low/high pairs for JPEG, JRBC, EJRBC, VCPU cache/non-cache, MMSCH non-cache regions, preemption fences, swap controls, and performance counters.
- Core VCN registers: power gating, scratches, address config, semaphores, context index/data, CGC, interrupts, LMI, MPC, GPCOM, VCPU cache offsets/sizes, reset, ring buffers, status, version, DMA, and output rings.

## Control Flow
There is no runtime control flow in this header. Consuming code uses it in a register-access sequence:

1. Pick an `mm...` macro for the desired hardware register.
2. Use the paired `_BASE_IDX` macro so the register accessor resolves the correct MMIO base region.
3. Combine the offset with field masks/shifts from a matching VCN 2.0.0 shift/mask header when constructing or decoding values.
4. Perform the actual read or write through AMDGPU MMIO helper macros.

The file order mirrors hardware address blocks and increasing register ranges. It starts with JPEG decode and encode blocks, proceeds through JRBC and JMI/JPEG-common blocks, then lists power-gating and the larger VCN decode/non-paged register spaces.

## Dependencies
- Depends only on the C preprocessor and has no includes, types, functions, or generated code.
- Depends semantically on AMD VCN 2.0.0 register specifications; the numeric offsets are hardware contract data.
- Intended consumers are AMDGPU VCN/JPEG driver sources and common register-access macros that understand the `_BASE_IDX` convention.
- Field-level interpretation depends on companion headers that define `__SHIFT` and `_MASK` macros for the same register names.

## Integration Points
- JPEG decode paths use the `uvd0_jpegnpdec` registers for ring setup, decode pitches, tiling/address configuration, interrupts, GPCOM messaging, and soft reset.
- JPEG encode paths use the encode control/status, luma/chroma base, tiling/address mode, GPCOM, CGC, and soft-reset registers.
- Scheduler and command-submission paths use JRBC and JRBC-ENC registers for ring-buffer state, IB state, urgent control, preemption, and fences.
- Memory-management integration occurs through JMI/LMI VMID, BAR low/high, swap-control, cache, non-cache, and MMSCH address registers.
- Power management and bring-up use PGFSM, power status, dynamic power-gating LMA/pause, scratch, VCPU cache, address config, clock gate/status/control, soft reset, and interrupt registers.
- Debug and observability use scratch registers, performance counters, version registers, status registers, and DMA/busy indicators.

## Risks
- Offset and base-index macros must be used as pairs. Using an offset with the wrong base index can address the wrong MMIO region even if the offset value looks plausible.
- This file intentionally contains duplicate-looking register families across decode, encode, JPEG, JRBC, EJRBC, RBC, and numbered ring variants. A wrong suffix can redirect reads or writes to a different engine or queue.
- Low/high 64-bit BAR pairs require correct ordering and full-width programming by consuming code; updating only one half can leave invalid GPU addresses.
- The offsets are generated hardware data. Manual edits can compile cleanly while breaking register programming at runtime.
- VCN 2.0.0-specific offsets should not be reused for another ASIC generation unless that generation explicitly shares the same register map.
- The header gives no access ordering, polling, timeout, or reset sequencing rules; those constraints must be preserved in the source files that use these constants.

## Test/Build Signals
- Compile coverage comes from building AMDGPU code paths that include VCN 2.0.0 register definitions; syntax errors or missing macros surface during compilation.
- Runtime signals require compatible AMD hardware or a test environment that exercises VCN/JPEG 2.0.0 initialization and command submission.
- Relevant checks include VCN firmware load, JPEG decode/encode ring tests, JRBC ring tests, interrupt delivery, power-gating transitions, suspend/resume, and absence of register-access faults or GPU timeout/reset logs.
- Because the file contains only constants, failures are usually indirect: incorrect offsets show up as failed ring initialization, stuck status polling, bad firmware communication, or memory-interface faults rather than local unit-test failures.
