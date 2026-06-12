# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.h

## Purpose
`amdgpu_vcn.h` declares the modern VCN media block interface, including command constants, DPG register access macros, firmware shared-memory layouts, per-instance state, RAS state, ring types, and public APIs.

## Important APIs/Data Structures
- Constants describe VCN stack/context size, firmware offset, max instances/rings, harvest flags, command opcodes, firmware shared flags, codec-disable masks, and reset/power status values.
- DPG macros (`RREG32_SOC15_DPG_MODE*`, `WREG32_SOC15_DPG_MODE*`, `SOC15_DPG_MODE_OFFSET`, `SOC24_DPG_MODE_OFFSET`) abstract indirect register access in dynamic power gating modes.
- `struct amdgpu_vcn_inst` stores per-instance device/index, VCPU BO state, decode/encode rings, IRQ/RAS IRQ, registers, DPG SRAM state, counters, firmware shared memory, locks, callback hooks, and unified-queue state.
- `struct amdgpu_vcn` stores global instance count, harvest config, RAS interfaces, instance masks, IP dump state, reset capabilities, caps, firmware version, and workload profile state.
- Firmware shared structs model VCN3/4/5 layouts, ring buffer setup, unified queues, firmware logging, SMU interface, DRM key workaround, queue decoupling, decode-buffer metadata, and RB metadata.
- Public APIs cover init/fini, suspend/resume, ring use, disabled-block checks, ring tests, firmware setup/logging, RAS, PSP SRAM update, sysfs/debugfs init, power gating, ring reset, IP dump, and workload profiles.

## Control Flow
The declarations support a per-instance lifecycle: early init loads firmware, software init allocates memory and sets callbacks, runtime ring begin/end handles power and counters, tests validate ring execution, and reset/dump paths capture state. Firmware shared structs provide a contract between driver and VCN firmware for feature flags and buffer addresses.

## Dependencies
The header includes `amdgpu_ras.h` and relies on AMDGPU core types, DRM printer, firmware headers, ring/IRQ/BO structures, kernel work/mutex/atomic primitives, SOC register macros, PSP ucode IDs, and RAS block enums.

## Integration Points
VCN connects to firmware loading, PSP SRAM updates, DRM scheduler rings, power gating callbacks, debugfs/sysfs, RAS poison handling, virtualization callbacks for SR-IOV, and ASIC-specific register programming through the macros and callback hooks.

## Risks
DPG macros depend on `adev` being in scope and on correct IP/register base indices. Firmware shared layout changes are ABI-sensitive with firmware. Unified queue behavior changes ring test and scheduling assumptions. Multiple instances, harvesting, per-instance firmware, and AID mappings increase the chance of incorrect indexing.

## Test/Build Signals
Compile coverage comes from VCN implementation and ASIC IP version files. Runtime signals include firmware version detection, ring tests for decode/encode/unified modes, correct firmware logging setup, reset mask sysfs visibility, RAS registration, IP dump correctness, and working DPG register programming on supported hardware.
