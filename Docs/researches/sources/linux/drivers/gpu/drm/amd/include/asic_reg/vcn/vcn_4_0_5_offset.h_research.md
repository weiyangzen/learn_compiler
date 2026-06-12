# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_offset.h

## Purpose

`vcn_4_0_5_offset.h` is a generated-style AMDGPU register offset header for the VCN 4.0.5 media block. It gives symbolic names for memory-mapped register offsets used by the driver to program video decode, JPEG, ring buffer, memory-interface, scheduling, power-gating, interrupt, and microcontroller/MES-related hardware.

The file contains only preprocessor definitions. It does not implement behavior itself; its purpose is to keep ASIC-specific register addresses centralized so VCN driver code can use stable names instead of hard-coded numeric offsets.

## Important APIs/Data Structures

The public interface is the macro namespace:

- `reg<NAME>` macros map a hardware register name to a dword offset, for example `regUVD_CGC_GATE`, `regUVD_RB_BASE_LO`, `regUVD_JPEG_CNTL`, `regVCN_UMSCH_MES_CNTL`, and `regVCN_MES_CNTL`.
- `reg<NAME>_BASE_IDX` macros pair each register with a register-base selector. In this header all observed base indices are `1`, which means consumers are expected to combine these offsets with base table entry 1 in the AMDGPU register access helpers.
- The include guard `_vcn_4_0_5_OFFSET_HEADER` prevents duplicate macro definitions when included transitively.

The macros are grouped by hardware address block comments and base addresses:

- `uvd_uvddec`, base `0x1fb00`: core UVD/VCN decode control, clock gating, GPCOM mailbox, interrupts, ring buffers, scratch registers, status/control, and basic decode surface setup.
- `uvd_ecpudec`, base `0x1fe00`: VCPU cache/non-cache windows, VCPU control, trace, and indirect access registers.
- `uvd_uvd_mpcdec`, base `0x1ff30`: motion/pixel cache controls, search/hit state, mux/ALU configuration, and MPC performance counters.
- `uvd_uvd_rbcdec`, base `0x1ff90`: ring buffer controller, indirect buffer size/update, write-pointer polling, semaphores, job start, and buffer status.
- `uvd_lmi_adpdec`, base `0x20090`: LMI adapter 64-bit BAR pairs, VMIDs, arbitration, latency/performance, memory credits, and prefetch controls.
- `uvd_jpegnpdec`, base `0x20f00`: JPEG decode control, ring buffer, SPS/tier state, interrupts, tiling/address configuration, output geometry, GPCOM, and scratch.
- `uvd_uvd_jrbc_dec`, base `0x21100`: JPEG ring buffer controller, preemption command/fence data, status, and scratch.
- `uvd_uvd_jmi_dec`, base `0x21200`: JPEG memory interface controls, VMIDs, read/write BARs, drop/memcheck state, latency/performance counters, swap controls, and atomic/fence paths.
- `uvd_uvd_jpeg_common_dec`, base `0x21400`: common JPEG interrupt, memcheck interrupt, active-function, master interrupt, and arbiter controls.
- `uvd_uvd_jpeg_common_sclk_dec`, base `0x21480`: JPEG clock-gating, memory clock-gating, soft reset, and perf-bank counters.
- `uvd_uvd_pg_dec`, base `0x1f800`: power-gating/DPG controls, scratch registers, address config, counters, features/version, doorbell controls, and ring read/write pointers.
- `uvd_vcn_umsch_dec`, base `0x21500`: unified scheduler/MES controls, AGDB write pointers, mailboxes, scheduler ring buffer, interrupts, busy/reset state.
- `uvd_vcn_cprs64dec`, base `0x21600`: VCN MES/RISC-style control/status registers, scratch/indexed data, trap/interrupt state, cache controls, timing counters, interrupt data slots, and DC aperture ranges.
- `uvd_vcn_hypdec`, base `0x21a00`: hypervisor-visible MES instruction/data base and bounds aliases.
- `uvd_slmi_adpdec`, base `0x21c00`: scheduler LMI non-cache BARs, VMID, control/status, and active function status.

There are 1,708 `reg...` macro definitions total, representing 854 register-offset macros and 854 corresponding `_BASE_IDX` macros.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time substitution:

1. A VCN 4.0.5 driver translation unit includes this header, often alongside the matching bitfield header `vcn_4_0_5_sh_mask.h`.
2. Driver code passes `reg...` and `reg..._BASE_IDX` macro pairs to AMDGPU register read/write helpers or uses local wrapper macros that hide the base-index selection.
3. The compiler substitutes the numeric offset and base index into those access paths.
4. The runtime driver writes or reads the corresponding MMIO register while initializing firmware, programming rings, managing interrupts, handling power states, or configuring memory apertures.

Several symbolic names intentionally alias the same offset. For example, per-subunit clock-gating names share common gate/control registers, and some MES instruction/data names share aliases such as IC/MIBASE and DC/MDBASE. Consumers must use the name that matches the functional context even when the numeric offset is identical.

## Dependencies

This file has no C includes and depends only on the C preprocessor. Its practical dependencies are external:

- AMDGPU register access infrastructure that interprets register offsets and `_BASE_IDX` values.
- The matching shift/mask header for VCN 4.0.5 fields, because this file provides addresses but not bit definitions.
- VCN 4.0.5 hardware documentation or generated register database that establishes the address blocks, offsets, and aliases.
- Driver code that selects this ASIC-specific header for the matching GPU IP version.

Because all base-index macros are fixed to `1`, the correctness of register access also depends on the driver register-base table matching that convention for this ASIC generation.

## Integration Points

The main integration point is the AMDGPU VCN implementation for IP version 4.0.5. Likely consumers include code paths that:

- Initialize VCN firmware and program VCPU cache/non-cache address windows.
- Configure decode and JPEG ring buffers through `RB`, `RBC`, `JRBC`, and `JMI` registers.
- Program LMI and S/LMI BAR, VMID, arbitration, memory check, and memory credit registers for GPU memory access.
- Enable, route, acknowledge, and diagnose UVD, JPEG, scheduler, and MES interrupts.
- Manage clock gating, soft reset, dynamic power gating, and power state status.
- Program unified scheduler and MES register state, including mailboxes, ring state, interrupt data, and aperture controls.

This header is tightly coupled with sibling VCN headers in the same directory. The nearby `vcn_4_0_5_sh_mask.h` supplies field masks/shifts for registers named here, while other versioned offset headers provide comparable names for different VCN IP revisions.

## Risks

- Register offsets are hardware contracts. A single incorrect hex value can cause writes to the wrong register, leading to hangs, bad memory accesses, failed decode/JPEG jobs, or interrupt storms.
- Aliased macros can hide semantic mistakes. Two names may expand to the same offset but represent different functional views; using the wrong symbolic name can make future maintenance or version comparisons error-prone.
- `_BASE_IDX` uniformity is fragile if copied to a variant whose register block belongs under a different base table entry.
- The file does not provide field masks. Writing whole registers without the matching shift/mask definitions can unintentionally disturb reserved or unrelated bits.
- Generated formatting and large macro volume make manual review difficult; small changes can be missed unless diffed against a trusted hardware register source.
- This header exposes privileged memory aperture, VMID, mailbox, scheduler, and interrupt controls. Incorrect programming can affect GPU isolation, virtualization behavior, or fault containment.

## Test/Build Signals

Useful validation signals are mostly compile-time and hardware/runtime oriented:

- The header should compile cleanly when included by the VCN 4.0.5 AMDGPU sources with no duplicate macro or missing macro diagnostics.
- A kernel build covering AMDGPU VCN 4.0.5 support is the basic integration signal because this file has no standalone unit tests.
- Runtime signals include successful VCN firmware load, ring test completion, decode/JPEG job submission, interrupt handling, suspend/resume, reset recovery, and power-gating transitions on matching hardware.
- Register access tracing or debugfs dumps can confirm that driver writes land on the intended VCN 4.0.5 offsets.
- Cross-checking generated offsets against the matching ASIC register database and `vcn_4_0_5_sh_mask.h` is the best static correctness check.
