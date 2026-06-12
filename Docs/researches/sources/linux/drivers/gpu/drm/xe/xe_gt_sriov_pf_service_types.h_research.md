# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_service_types.h

## Purpose
Defines GT-level PF SR-IOV service state for VF/PF ABI versioning and shared runtime register data.

## Important APIs/data structures
`xe_gt_sriov_pf_service_version` stores major/minor ABI values. `xe_gt_sriov_pf_service_runtime_regs` stores pointers to static register descriptors, captured values, and count. `xe_gt_sriov_pf_service` groups base/latest versions and runtime data.

## Control flow
Service init allocates value storage; update refreshes `values`; request processing reads these fields to answer VF relay queries.

## Dependencies
Forward-declares `struct xe_reg` and uses Linux integer types.

## Integration points
Embedded in `xe_gt_sriov_pf.service` and mirrored in per-VF negotiated versions within PF metadata.

## Risks
The register descriptor pointer references static arrays in the service implementation; code must not free it. The values pointer is DRM-managed and valid only for the device lifetime.

## Test/build signals
Runtime debugfs `runtime_registers` output confirms allocation and updates populated the structure.
