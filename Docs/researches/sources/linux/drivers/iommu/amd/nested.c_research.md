# Research: sources/linux/drivers/iommu/amd/nested.c

## Purpose

This file implements AMD nested IOMMU domains for iommufd-backed virtual IOMMUs. It accepts userspace-provided guest DTE state, validates it, maps guest domain IDs to host domain IDs, and programs physical AMD DTEs that combine a host stage-2 parent domain with guest translation controls.

## Important APIs/Data Structures

- `amd_iommu_alloc_domain_nested()` is the nested-domain allocator used by vIOMMU code. It consumes `IOMMU_HWPT_DATA_AMD_GUEST` user data.
- `struct nested_domain` stores the generic domain, copied guest DTE (`gdte`), guest domain ID, vIOMMU pointer, and shared `guest_domain_mapping_info`.
- `struct guest_domain_mapping_info` is stored in `amd_iommu_viommu.gdomid_array` and refcounts a guest-DomID to host-DomID mapping.
- `validate_gdte_nested()` enforces allowed guest DTE fields, guest paging level constraints, nonzero GCR3 when V/GV requires it, GLX restrictions, and host five-level support.
- `set_dte_nested()` merges parent AMDv1 page-table hardware information, mapped hDomID, and guest translation fields into a new DTE.
- `nested_domain_ops` provides `.attach_dev` and `.free`.

## Control Flow

Allocation verifies the user-data type, allocates a nested domain, copies the guest DTE from userspace, validates it, extracts the guest DomID, and initializes the domain as `IOMMU_DOMAIN_NESTED`. It then locks the vIOMMU gDomID xarray. If an existing mapping has a nonzero refcount, the nested domain reuses its hDomID. Otherwise it allocates a new AMD protection-domain ID as the hDomID, stores it in the mapping, and starts the refcount.

Attach rejects devices with PASID enabled for this path, locks the device data, builds a nested DTE, writes it through `amd_iommu_update_dte()`, and unlocks. Free decrements the mapping refcount under the xarray lock; the last user removes the mapping, frees the hDomID, and frees both mapping and nested-domain memory.

## Dependencies

The file depends on Linux IOMMU and refcount APIs, iommufd UAPI types, and AMD local definitions from `amd_iommu.h`. It calls AMD helpers from `iommu.c` for DTE clearing, AMDv1 DTE construction, DTE update, and domain ID allocation/freeing.

## Integration Points

The allocator is intended to be exposed via `struct iommufd_viommu_ops.alloc_domain_nested`. The vIOMMU state initialized in `iommufd.c` owns `gdomid_array` and the parent domain pointer used here. Parent-domain flushes in `iommu.c` iterate the vIOMMU list and invalidate every hDomID created by this file so nested stage-2 changes do not leave stale translations.

## Risks

Guest DTE validation is security critical because it controls which userspace-provided bits can reach hardware. The gDomID to hDomID mapping must stay stable within a vIOMMU to avoid TLB tag aliasing; refcount or xarray lifetime bugs would break that invariant. Attach assumes PASID is disabled and directly updates the DTE, so mixing this with PASID/SVA paths is unsafe. Five-level guest paging is gated on host capability and must remain synchronized with AMD global mode detection.

## Test/Build Signals

Build coverage requires AMD IOMMU nested/iommufd support and the UAPI definitions for `IOMMU_HWPT_DATA_AMD_GUEST`. Runtime validation should exercise nested-domain allocation with valid and invalid DTEs, repeated allocations with the same gDomID, attach to devices without PASID enabled, parent-domain flushes that include nested hDomIDs, and final free returning hDomIDs to the AMD protection-domain ID allocator.
