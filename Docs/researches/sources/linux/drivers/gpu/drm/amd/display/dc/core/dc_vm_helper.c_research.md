# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_vm_helper.c

## Purpose

`dc_vm_helper.c` provides small glue helpers for display GPU virtual-memory setup. It initializes VMID tracking, asks HWSS to program system and per-VM address contexts, caches the physical address configuration in `struct dc`, and reports which VMIDs are currently in use by HUBP instances.

## Important APIs/Data Structures

- `vm_helper_mark_vmid_used(struct vm_helper *vm_helper, unsigned int pos, uint8_t hubp_idx)` records a VMID bit for a HUBP.
- `dc_setup_system_context(struct dc *dc, struct dc_phy_addr_space_config *pa_config)` calls `dc->hwss.init_sys_ctx()` and stores the physical aperture/GART configuration in `dc->vm_pa_config`.
- `dc_setup_vm_context(struct dc *dc, struct dc_virtual_addr_space_config *va_config, int vmid)` calls `dc->hwss.init_vm_ctx()` for a specific VMID.
- `dc_get_vmid_use_vector(struct dc *dc)` ORs together VMID usage bits across all HUBPs.
- `vm_helper_init(struct vm_helper *vm_helper, unsigned int num_vmid)` stores the VMID count and clears usage history.
- Important structures are `struct vm_helper`, `struct vmid_usage`, `struct dc`, `struct dc_phy_addr_space_config`, and `struct dc_virtual_addr_space_config`.

## Control Flow

VM setup starts with `dc_setup_system_context()`. If the HWSS `init_sys_ctx` callback exists, the helper calls it, receives the supported VMID count, copies the supplied physical address-space configuration into `dc->vm_pa_config`, marks that cached config valid, enables `dc->dml2_options.gpuvm_enable`, and calls `dc_z10_save_init()`.

Per-VM setup is direct: `dc_setup_vm_context()` forwards the virtual address-space config and VMID to `dc->hwss.init_vm_ctx()` with no local validation. VMID use tracking is independent of programming: `vm_helper_mark_vmid_used()` shifts the previous current usage into history slot 0 and stores the new `1 << pos` bit in slot 1 for a HUBP. `dc_get_vmid_use_vector()` ORs both slots for every `MAX_HUBP` entry.

`vm_helper_init()` records `num_vmid` and clears the `hubp_vmid_usage` array for all `MAX_HUBP` instances.

## Dependencies

- Includes `vm_helper.h` for VM helper structures and `dc.h` for DC address-space types and declarations.
- Depends on `dc->hwss.init_sys_ctx`, `dc->hwss.init_vm_ctx`, `dc->hwseq`, `dc->vm_helper`, and `dc_z10_save_init()`.
- Uses `MAX_HUBP`, `memcpy`, and `memset` from the surrounding display/kernel environment.

## Integration Points

The helpers are part of the DC public API declared in `dc.h`. They connect display-manager GPUVM setup to HWSS callbacks that program HUBBUB/HUBP address translation state. The cached `dc->vm_pa_config` supports later restore or power-gating flows, and the VMID usage vector can be consumed by resource management or diagnostics that need to know which VMIDs have been touched by display pipes.

## Risks

- `vm_helper_mark_vmid_used()` copies `hubp_vmid_usage[hubp_idx]` into a local variable and updates the local copy only; this file does not write the modified `vmids` back to `vm_helper->hubp_vmid_usage[hubp_idx]`. As written, the function appears to have no lasting effect.
- `1 << pos` can overflow or produce undefined behavior for large `pos` values relative to `int` width.
- `dc_setup_vm_context()` assumes `dc->hwss.init_vm_ctx` is non-null, unlike `dc_setup_system_context()` which checks its callback.
- Helpers assume non-null `dc`, `vm_helper`, and config pointers.
- `dc_get_vmid_use_vector()` assumes `dc->vm_helper` is initialized and that `MAX_HUBP` matches the allocated usage array.

## Test/Build Signals

Compile coverage should include `vm_helper.h` and `dc.h` users. Runtime tests should verify that system context setup calls HWSS, caches a valid physical config, enables GPUVM for DML2, and returns the HWSS VMID count. VMID tracking tests should cover initialization, marking, and aggregate vector generation; the current local-copy behavior in `vm_helper_mark_vmid_used()` is a high-priority assertion target.
