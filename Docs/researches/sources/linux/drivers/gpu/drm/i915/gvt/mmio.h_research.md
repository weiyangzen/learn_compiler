# Research: sources/linux/drivers/gpu/drm/i915/gvt/mmio.h

## Purpose
This header defines the GVT MMIO emulation interface. It exposes platform device masks, the per-register MMIO handler descriptor, function signatures for vGPU MMIO lifecycle and trap emulation, and helper entry points used by PM resume and engine context code.

## Important APIs/Data Structures
- Device masks `D_BDW`, `D_SKL`, `D_KBL`, `D_BXT`, `D_CFL`, and aggregate masks such as `D_GEN9PLUS` and `D_ALL` gate handler registration by platform.
- `gvt_mmio_func` is the common read/write callback signature.
- `struct intel_gvt_mmio_info` stores offset, read-only mask, read handler, write handler, and hash node.
- Prototypes cover global MMIO table setup/cleanup/iteration, per-vGPU MMIO init/reset/cleanup, GPA-to-MMIO translation, read/write emulation, default handlers, mask writes, and PM restore.

## Control Flow
GVT device init calls `intel_gvt_setup_mmio_info()` to build the global table. vGPU creation calls `intel_vgpu_init_mmio()` and reset paths call `intel_vgpu_reset_mmio()`. Runtime traps call `intel_vgpu_emulate_mmio_read()` or `intel_vgpu_emulate_mmio_write()`, which dispatch into `intel_vgpu_mmio_reg_rw()`. PM resume uses `intel_gvt_restore_fence()` and `intel_gvt_restore_mmio()`.

## Dependencies
The header includes `linux/types.h` and forward-declares `struct intel_gvt` and `struct intel_vgpu`. Its consumers are the MMIO implementation, handler registration file, KVMGT BAR emulation, and engine MMIO context code.

## Integration Points
- `handlers.c` defines most functions declared here and fills `struct intel_gvt_mmio_info`.
- `mmio.c` defines per-vGPU MMIO allocation/reset and trap routing.
- `kvmgt.c` uses the trap API for VFIO BAR0 accesses and PM resume hooks.
- `mmio_context.c` relies on MMIO table attributes and render-MMIO-to-engine mapping.

## Risks
The platform masks are used broadly in handler registration; a wrong mask can expose unsupported registers or hide needed ones. `struct intel_gvt_mmio_info` is compact but central, so callback signature or mask semantics changes must be synchronized across all handlers. The header intentionally hides several attribute details, making implementation-side flag behavior important to review with any MMIO policy change.

## Test/Build Signals
Compilation of `handlers.c`, `mmio.c`, `kvmgt.c`, and `mmio_context.c` verifies prototype consistency. Runtime validation is indirect through successful MMIO trap handling, vGPU reset, guest boot, and PM resume state restore.
