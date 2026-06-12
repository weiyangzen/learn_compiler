# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.h

## Purpose
Declares PF GT SR-IOV service functions for runtime data initialization/update, relay request processing, and debug printing.

## Important APIs/data structures
Exposes `xe_gt_sriov_pf_service_init`, `xe_gt_sriov_pf_service_update`, `xe_gt_sriov_pf_service_print_runtime`, and conditionally `xe_gt_sriov_pf_service_process_request`.

## Control flow
PF initialization allocates service state, platform update refreshes captured runtime values, relay routing invokes `process_request`, and debugfs prints runtime registers.

## Dependencies
Uses Linux type/error headers and forward declarations for `xe_gt` and `drm_printer`.

## Integration points
Connected to GuC relay request routing, VF runtime query support, and PF debugfs.

## Risks
Without `CONFIG_PCI_IOV`, request processing returns `-EPROTO`; relay callers need configuration guards or error propagation.

## Test/build signals
Build both PCI IOV paths; runtime tests should confirm request processing is available only in PF IOV builds.
