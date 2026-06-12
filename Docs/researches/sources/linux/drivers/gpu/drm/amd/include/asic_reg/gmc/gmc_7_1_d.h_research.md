# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_d.h

## Purpose

`gmc_7_1_d.h` is a generated-style AMDGPU hardware register address header for the GMC 7.1 block. It gives the driver symbolic names for direct memory-controller, virtual-memory, ATC, crossbar, performance-counter, memory-sequencer, PHY, training, BIST, and indexed debug register offsets.

The file does not implement any executable behavior. Its role is to keep low-level driver code from hard-coding raw register numbers when programming or observing the GMC 7.1 memory subsystem. It is protected by `GMC_7_1_D_H` and consists almost entirely of `#define` constants.

## Important APIs and Data Structures

The exported API is the macro namespace. The header defines 1,437 register/index constants:

- `mmMC_*` direct register offsets for memory-controller configuration, arbitration, client interface, hub routing, crossbar, sequencer, memory PHY, power management, training, BIST, and debug/control blocks.
- `mmVM_*` direct register offsets for GPU virtual-memory L2 control, contexts, page-table base/start/end addresses, invalidate request/response, PRT aperture setup, fault status, and identity aperture registers.
- `mmATC_*` direct register offsets for Address Translation Cache aperture, ATS control/status/fault reporting, L1/L2 controls, VMID-to-PASID mappings, and ATC performance counters.
- `mmGMCON_*` direct register offsets for the GMC controller RAM engine, register-save ranges, performance monitoring, power-gating FSM, masks, low-power targets, and debug controls.
- `ixMC_TSM_DEBUG_*` and `ixMC_IO_DEBUG_*` indexed register identifiers used through the sequencer debug index/data ports rather than as ordinary direct MMIO offsets.
- Repeated channel, client, and lane families such as `MCDW`/`MCDX`/`MCDY`/`MCDZ`/`MCDS`/`MCDT`/`MCDU`/`MCDV`, `D0`/`D1`, byte lanes, bit remap registers, and low-power `_LP` timing variants.

Important register groups visible in the file include:

- Core MC setup and channel mapping around `mmMC_CONFIG`, `mmMC_SHARED_CHMAP`, `mmMC_SHARED_CHREMAP`, framebuffer/aperture registers, and memory power or blackout controls.
- Arbiter controls under `mmMC_ARB_*`, including timing, credits, refresh, clock gating, bandwidth/latency accounting, ECC-related registers, and later HARSH bandwidth-shaping registers.
- Client interface and hub controls under `mmMC_CITF_*` and `mmMC_HUB_*`, covering request/writeback credits, per-client read/write ports, bypass paths, status, and idle/power behavior.
- XPB and XBAR routing under `mmMC_XPB_*` and `mmMC_XBAR_*`, including source apertures, destination maps, peer/system BARs, interface status, and crossbar credit/performance controls.
- VM/ATC address-translation controls under `mmVM_*` and `mmATC_*`.
- Memory sequencer, DRAM timing, PHY, PLL, training, BIST, and low-power controls under `mmMC_SEQ_*`, `mmMC_IO_*`, `mmMC_TRAIN_*`, `mmMC_BIST_*`, `mmMPLL_*`, `mmMCLK_*`, and related families.

## Control Flow

There is no runtime control flow. The only control structure is the include guard:

- `#ifndef GMC_7_1_D_H`
- `#define GMC_7_1_D_H`
- macro definitions
- `#endif /* GMC_7_1_D_H */`

Runtime sequencing is imposed by the C code that includes this header and passes these constants to the AMDGPU register-access helpers. This file only maps names to numeric identifiers.

## Dependencies

The header has no `#include` directives and does not depend on structs, enums, inline functions, or kernel types. It depends only on the C preprocessor.

Its practical dependencies are conventions shared by AMDGPU register headers:

- `mm*` constants are expected to be consumed by direct register access paths for the appropriate address space.
- `ix*` constants are expected to be consumed through indexed register access, especially via debug index/data register pairs such as `mmMC_SEQ_TSM_DEBUG_INDEX`/`mmMC_SEQ_TSM_DEBUG_DATA` and `mmMC_SEQ_IO_DEBUG_INDEX`/`mmMC_SEQ_IO_DEBUG_DATA`.
- Companion headers for the same hardware generation normally provide bit shifts, masks, defaults, or field meanings. This file only provides addresses and indexed IDs.

## Integration Points

This file integrates with the AMD GPU DRM driver wherever GMC 7.1 hardware support needs stable symbolic register names. Likely consumers include memory-controller initialization, virtual-memory setup, fault handling, power management, clock gating, memory training, diagnostic, and performance-monitoring code.

Key integration surfaces are:

- Register read/write helpers that accept `mmMC_*`, `mmVM_*`, `mmATC_*`, and `mmGMCON_*` offsets.
- Indexed register helpers that select an index register and then access a paired data register for `ixMC_TSM_DEBUG_*` and `ixMC_IO_DEBUG_*` entries.
- GMC/VM initialization paths that program framebuffer location, AGP/system apertures, VM contexts, page-table bases, L2 controls, invalidate registers, and fault-default addresses.
- Memory-controller tuning paths that program arbitration, refresh, DRAM timing, sequencer timing, memory PHY, PLL, power-management, and training registers.
- Debug and telemetry paths that read status registers, performance counters, BIST results, ATC/VM fault registers, hub/client credits, and sequencer or IO debug state.

Because the addresses are ASIC-generation specific, this header should be selected only for code paths targeting GMC 7.1-compatible hardware.

## Risks

- A wrong numeric offset can turn a harmless status read or field update into access to a different hardware register, potentially causing hangs, corruption, failed memory initialization, or misleading diagnostics.
- The header has no access-mode metadata. Callers must know externally whether each register is read-only, write-only, write-one-to-clear, latched, timing-sensitive, indexed, or safe to access during low-power states.
- `mm` and `ix` names require different access mechanisms. Using an indexed ID as a direct MMIO offset, or using a direct offset through an indexed path, can compile cleanly while accessing the wrong hardware location.
- Many families are repetitive across clients, channels, pseudo-channels, lanes, and low-power variants. Copy/paste mistakes between `RDREQ`, `WDP`, `WRRET`, `D0`/`D1`, `_LP`, or `MCD*` variants are difficult to spot by eye.
- Some logical registers may share related address ranges or packed hardware words. Consumers need matching mask/shift definitions to avoid updating unrelated fields.
- Manual edits risk divergence from AMD's authoritative register documentation and from companion register headers for the same ASIC block.

## Test and Build Signals

- The direct build signal is successful preprocessing/compilation of translation units that include this header; `GMC_7_1_D_H` should prevent duplicate inclusion in a single translation unit.
- Since the file contains no functions, there are no unit-testable execution paths inside it. Validation is primarily compile-time and hardware-integration based.
- Static checks can verify that macro names are unique, the include guard matches the filename, all constants follow expected `mm`/`ix` naming conventions, and indexed debug constants are not accidentally used as direct offsets.
- Runtime confidence comes from GMC 7.1 systems completing memory-controller initialization, VM setup, TLB invalidation, page-fault reporting, ATC/ATS configuration, power-management transitions, memory training, BIST, and performance-counter reads without register-access faults.
- Consumer build failures would usually appear as undefined register names when this header is missing from an expected include chain, or as macro redefinition warnings if another included register header exposes incompatible names.
