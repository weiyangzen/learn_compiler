# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.c

## Purpose
Implements PF GT services consumed by VFs through GuC relay: ABI handshake and runtime register queries. It also captures runtime MMIO register values for sharing with VFs.

## Important APIs/data structures
Public APIs are `xe_gt_sriov_pf_service_init`, `update`, `process_request`, and `print_runtime`. Runtime state is `xe_gt_sriov_pf_service.runtime`, holding selected register arrays and captured values.

## Control flow
Init selects a platform/version-specific runtime register list and allocates value storage. Update reads all registers. Relay requests dispatch by action: handshake negotiates VF/PF ABI version through device-level service code; runtime query returns offset/value pairs with pagination and remaining count.

## Dependencies
Depends on GuC relay ABI, GT/GUC registers, MMIO reads, adjusted MMIO addresses, PF service negotiation helpers, DRM managed allocation, and SR-IOV logging.

## Integration points
VF code calls this through GuC relay actions. PF debugfs exposes captured runtime registers. PF service init/update must run before VFs query runtime data.

## Risks
Register lists are platform-sensitive and stale lists can expose missing or wrong runtime state to VFs. Runtime query is gated on negotiated ABI 1.0; missing handshake returns access errors.

## Test/build signals
Validate platform register selection, runtime query pagination, response buffer limits, and ABI handshake failure paths.
