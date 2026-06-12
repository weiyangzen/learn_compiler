# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c

## Purpose

This file provides Aldebaran-specific KFD-to-KGD callbacks layered on top of the GFX9 and Arcturus helper implementations. Its main additions are debug trap programming, trap override validation, wave launch mode handling, and address watch register programming for Aldebaran hardware.

## Important APIs/Data Structures

- `kgd_aldebaran_enable_debug_trap()` programs `SPI_GDBG_PER_VMID_CNTL` for a VMID and can restore saved debug state.
- `kgd_aldebaran_disable_debug_trap()` clears or preserves trap enablement based on `keep_trap_enabled`.
- `kgd_aldebaran_validate_trap_override_request()` reports supported trap mask bits and validates trap override modes.
- `kgd_aldebaran_set_wave_launch_trap_override()` updates trap override controls and returns the previous debug control value to the caller.
- `kgd_aldebaran_set_wave_launch_mode()` updates wave launch mode bits for a VMID.
- `kgd_gfx_aldebaran_set_address_watch()` programs TCP watch address low/high registers and returns control bits for a watchpoint.
- `aldebaran_kfd2kgd` is the integration table that combines generic GFX9 compute queue callbacks, Arcturus SDMA callbacks, and Aldebaran-specific debug callbacks.

## Control Flow

- KFD calls into `aldebaran_kfd2kgd` rather than directly selecting individual helpers.
- Compute HQD, HIQ, PASID/VMID, VM page table, occupancy, wait count, trap handler, and reset operations are delegated to `kgd_gfx_v9_*`.
- SDMA queue load, dump, occupancy, and destroy operations are delegated to the Arcturus SDMA helpers.
- Debugger operations flow through this file: enable/disable trap, validate override, apply wave launch trap override, set launch mode, set address watch, and clear address watch through the shared GFX9 clear helper.

## Dependencies

- Depends on `amdgpu_amdkfd.h` for the KFD bridge types and on `amdgpu_amdkfd_aldebaran.h` for exported Aldebaran prototypes.
- Depends on `amdgpu_amdkfd_arcturus.h` for Aldebaran reuse of the Arcturus SDMA HQD implementation.
- Depends on `amdgpu_amdkfd_gfx_v9.h` for the shared GFX9 callback implementations.
- Uses GFX register offsets/masks through included generated register headers and AMDGPU register access helpers.

## Integration Points

- The exported `aldebaran_kfd2kgd` table is the hardware-family entry point consumed by KFD device setup.
- This file reuses the GFX9 callback surface rather than duplicating full queue-management code, so it is an override layer for Aldebaran-specific debug behavior.
- Address watch setup integrates with debugger-facing KFD APIs that need hardware watchpoints for a debug VMID.

## Risks

- Debug trap state is per-VMID and register-backed; incorrect preservation or restore can leak debugger state between processes or leave traps armed after detach.
- The file mixes reused GFX9/Arcturus callbacks with local overrides. Adding a new callback to one generation without updating this table can create subtle feature gaps.
- Watchpoint programming depends on address alignment, mask encoding, watch id stride, and high/low register ordering.
- Trap override validation must stay aligned with what the hardware and debugger ABI expose.

## Test/Build Signals

- Build signal: successful compilation verifies the Aldebaran table matches `struct kfd2kgd_calls` and the reused GFX9/Arcturus prototypes.
- Runtime signal: KFD debugger attach/detach, trap override changes, wave launch mode changes, and address watchpoint setup exercise the local code.
- Queue signal: ordinary compute and SDMA queue creation on Aldebaran validates that the delegated GFX9 and Arcturus callbacks remain compatible.
