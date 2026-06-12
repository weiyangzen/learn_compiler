# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_d.h

## Purpose
`gmc_7_0_d.h` is a register-address definition header for the AMDGPU/DRM GMC 7.0 memory-controller block. It gives driver code stable C preprocessor names for memory-mapped register offsets used to configure or inspect memory arbitration, the memory hub, virtual memory, ATC/IOMMU translation, peer routing, performance counters, power-gating control, and related GPU memory-controller hardware.

The file contains no executable logic. Its value is as a hardware contract: each `mm...` macro maps a symbolic register name to the numeric offset expected by the GMC 7.0 ASIC register access path.

## Important APIs/Data Structures
- Include guard `GMC_7_0_D_H` prevents duplicate macro definitions when multiple ASIC register headers are included through shared AMDGPU headers.
- `#define mm... <hex>` register macros are the public surface of this header. They are plain integer constants rather than typed objects, inline helpers, enums, or functions.
- Major macro families include:
  - `mmMC_ARB_*` for memory-controller arbitration, DRAM timing, refresh, latency, credits, ECC/GECC debug, and bandwidth controls.
  - `mmMC_CITF_*`, `mmMC_HUB_*`, and `mmMC_RPB_*` for client interface, hub request/return paths, write data paths, request credits, and reorder/write-combine buffers.
  - `mmMC_VM_*` and `mmVM_*` for framebuffer aperture, AGP/system aperture, VM contexts, page-table base/start/end addresses, invalidate request/response, PRT aperture, L2 status/control, and fault reporting registers.
  - `mmMC_XPB_*` and `mmMC_XBAR_*` for crossbar, peer-to-peer, XDMA, routing aperture, destination-map, credit, and performance-monitor registers.
  - `mmATC_*` and `mmCHUB_ATC_*` for address translation cache apertures, ATS state, VMID-to-PASID mappings, L1/L2 status/debug, and ATC performance counters.
  - `mmGMCON_*` for graphics memory controller control, register-save ranges, power-gating FSM access, masks, debug, and performance monitor registers.
  - `mmMC_FUS_*` for fusion/APU-style DRAM aperture, chip-select base/mask, bank mapping, and arbitration controls.
- The header defines 630 register offsets, all using the AMDGPU `mm` naming convention used by register access macros elsewhere in the driver.

## Control Flow
There is no runtime control flow in this file. The preprocessing flow is:

1. The compiler sees the license block and include guard.
2. The header defines symbolic constants for GMC 7.0 registers.
3. Including C files use those constants in register read/write helper macros or tables.
4. The include guard closes with `#endif`.

Any ordering in the file is organizational and hardware-block oriented. Runtime sequencing, locking, polling, and register access ordering live in the consuming AMDGPU code, not in this header.

## Dependencies
- The file has no `#include` dependencies and depends only on the C preprocessor.
- It implicitly depends on AMDGPU's register-access conventions, where `mm`-prefixed offsets are consumed by macros such as MMIO read/write helpers and often paired with sibling headers that define bit masks, shifts, or indexed register variants.
- It depends on the GMC 7.0 hardware register map remaining accurate for the ASIC generation targeted by this header.

## Integration Points
- Integrated by AMDGPU source files and generated ASIC register aggregation headers that configure Southern Islands/Sea Islands-era GMC 7.0 hardware blocks.
- Pairs conceptually with register mask/shift headers for the same block; this file supplies addresses, while companion headers usually supply field encodings.
- VM setup code can use `mmMC_VM_*` and `mmVM_*` offsets for apertures, page-table base addresses, invalidation, context protection faults, and L2 controls.
- Memory-controller initialization and tuning paths can use `mmMC_ARB_*`, `mmMC_CITF_*`, `mmMC_HUB_*`, `mmMC_RPB_*`, `mmMC_XBAR_*`, and `mmMC_XPB_*` offsets for arbitration, credits, routing, timings, crossbar setup, and performance counters.
- Power management and diagnostics can use `mmMC_CG_*`, `mmMC_HUB_MISC_*`, `mmGMCON_*`, ATC debug/status registers, and performance counter registers.

## Risks
- Register offsets are hardware ABI values. A wrong number can read or write the wrong register, which can cause hangs, memory corruption, bad VM fault handling, broken display/GPU memory access, or subtle performance regressions.
- Because the macros are untyped integer constants, the compiler cannot distinguish address constants from values, masks, or registers for a different ASIC generation.
- Similar register names across generations raise copy/paste risk; using a GMC 7.0 offset with code intended for another GMC version can be build-clean but hardware-wrong.
- The file defines addresses only. Consumers must combine them with the correct bitfield masks, polling conditions, endianness assumptions, and access ordering from other AMDGPU code.
- Manual edits are risky because generated ASIC register headers are usually synchronized with vendor register databases; local edits can drift from other generated headers.

## Test/Build Signals
- Build signal is primarily compile-time: missing or renamed macros will break AMDGPU objects that include this header, while duplicate definitions would be caught by the preprocessor/compiler.
- There are no unit tests for this header alone because it has no functions or data structures with runtime behavior.
- Functional validation comes from AMDGPU bring-up and regression paths that exercise memory initialization, VM setup, GPU reset/resume, page fault reporting, peer/XDMA paths, and performance counter access on GMC 7.0 hardware.
- Static review should compare offsets against the authoritative GMC 7.0 register source and companion mask/shift headers; successful compilation alone cannot prove that the numeric offsets are correct.
