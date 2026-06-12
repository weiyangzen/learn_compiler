# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h

## Purpose

This generated header records reset/default values for MMHUB 1.0 registers. It is a hardware default-value table used by AMDGPU code and register tooling to know expected initial values for MMHUB data-arbitration, memory-engine arbitration, page-control, TLB, VM, invalidation, shared VM aperture, ATS/IOMMU, and performance-counter registers.

## Important APIs/data structures

The exported API is a flat list of `mmREGISTER_DEFAULT` macros, each mapping a register name to a 32-bit reset/default value. The file is grouped by address-block comments:

- `mmhub_dagbdec`: duplicated `DAGB0` and `DAGB1` read/write client, credit, virtual-channel, FIFO, delay, misc, reserved, and performance-counter defaults.
- `mmhub_ea_mmeadec`: duplicated `MMEA0` and `MMEA1` DRAM and IO client-to-group mappings, group-to-VC maps, lazy timers, CAM controls, page burst, priority/quantum controls, address normalization, address decode/hash/harvest registers, SDP arbitration/credits, EDC/DSM, misc, and performance counters.
- `mmhub_pctldec`: global and per-PCTL power/deep-sleep, register-engine RAM, execute, misc, and state-controller save-range defaults.
- `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, and `mmhub_l1tlb_vml1prdec`: L1 TLB status and perf-counter defaults.
- `mmhub_utcl2_atcl2dec`: ATC L2 control, status, cache data, power, clock-gating, and misc defaults.
- `mmhub_utcl2_vml2pfdec`: VM L2 control/status, dummy page fault, protection fault, identity aperture, cache parity, bank select, and clock-gating defaults.
- `mmhub_utcl2_vml2vcdec`: VM context controls, context disable, invalidate engine semaphore/request/ack/range registers, and per-context page-table base/start/end defaults.
- `mmhub_utcl2_vml2pldec` and `mmhub_utcl2_vml2prdec`: VM L2 perf-counter config/result defaults.
- `mmhub_utcl2_vmsharedhvdec`, `mmhub_utcl2_vmsharedpfdec`, and `mmhub_utcl2_vmsharedvcdec`: VF framebuffer size offsets, MARC apertures, IOMMU/ATS controls, NB/MMIO/DRAM/aperture controls, FB/AGP/system aperture, steering, reset, memory power, and local HBM range defaults.
- `mmhub_utcl2_atcl2pfcntrdec` and `mmhub_utcl2_atcl2pfcntldec`: ATC L2 perf-counter value and config defaults.

## Control flow

There is no executable control flow. The operational flow is table lookup by macro name:

1. Register-access code or tooling selects a register name from the matching MMHUB offset/header set.
2. It uses the corresponding `_DEFAULT` macro as an expected reset value, initialization seed, or comparison baseline.
3. Hardware bring-up, reset, suspend/resume, or diagnostics code may compare live register values against these defaults or program registers from version-specific tables.

Repeated numbered blocks such as `DAGB0`/`DAGB1`, `MMEA0`/`MMEA1`, VM contexts 0-15, invalidate engines 0-17, and VF registers 0-15 imply loop-friendly consumers, but the header itself leaves enumeration and iteration to callers.

## Dependencies

The file depends only on the C preprocessor and its include guard `_mmhub_1_0_DEFAULT_HEADER`. It has no includes and defines no structures. It must be paired with the MMHUB 1.0 offset and field-mask headers that define register addresses and bit meanings. Its values are specific to the MMHUB 1.0 hardware generation.

## Integration points

This header integrates with AMDGPU MMHUB initialization, ASIC register dumps, reset-state checks, power-management save/restore logic, VM/TLB setup, ATS/IOMMU support, SR-IOV/VF aperture setup, and performance-counter tooling. The default values also act as documentation for which registers reset to enabled, disabled, zeroed, all-ones masks, or nonzero hardware-tuned arbitration parameters.

The file connects indirectly with memory clients such as graphics, DMA, display, and virtualization paths through the MMHUB fabric. For example, VM context defaults and invalidate-engine defaults matter to page-table programming; DAGB and MMEA arbitration defaults affect read/write request routing and priority; shared VM aperture defaults affect framebuffer, AGP, system aperture, local HBM, and VF address-space setup.

## Risks

The values are hardware-generation-specific. Applying MMHUB 1.0 defaults to another MMHUB version can break address decoding, VM protection, fabric arbitration, or power behavior. Many defaults are repeated patterns such as `0xfe5fe0f9`, `0xff2ff082`, `0x88888888`, `0x11111111`, `0xffffffff`, and zero; accidental mechanical edits can look plausible while still changing hardware policy.

Some defaults represent masks or disabled fault/status state rather than values drivers should blindly write during runtime. All-ones protection/fault masks, zeroed page-table base/start/end fields, invalidate request defaults, and address decode masks must be interpreted with companion field definitions. Registers named status, counter, pending, ack, or FIFO are generally observation points; writing defaults to them may be invalid or have side effects depending on hardware semantics.

## Test/build signals

The direct build signal is successful preprocessing and compilation of AMDGPU MMHUB code that includes the header. Runtime validation includes MMHUB initialization on MMHUB 1.0 ASICs, register dump comparisons against expected reset state, VM context enablement, TLB invalidation tests, page-fault handling tests, ATS/IOMMU checks, suspend/resume save-restore checks, SR-IOV aperture tests, and performance-counter readout tests.

Static review should compare the generated values against the authoritative AMD register database for MMHUB 1.0 and against matching offset/mask headers. Because the file is a generated constant table, suspicious changes are changed numeric defaults, missing numbered instances, mismatched block duplication between 0 and 1 instances, or default values that no longer match expected reset behavior.
