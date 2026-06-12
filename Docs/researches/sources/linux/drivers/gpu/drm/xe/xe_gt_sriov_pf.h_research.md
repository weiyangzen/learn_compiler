# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf.h

## Purpose
`xe_gt_sriov_pf.h` declares per-GT SR-IOV PF lifecycle, hardware, restart, sanitize, and policy-query hooks, with stubs for builds without PCI IOV.

## Important APIs and Data Structures
When `CONFIG_PCI_IOV` is enabled, the header declares PF early/full init, wait-ready, hardware init, VF hardware sanitize, stop preparation, reset restart, and scheduler-group policy query functions. When disabled, most functions become no-op or success-returning inline stubs, and scheduler groups report false.

## Control Flow
GT lifecycle code can call these hooks unconditionally; compile-time stubs make non-IOV builds avoid PF implementation dependencies.

## Dependencies
The header includes `linux/types.h` and forward-declares `struct xe_gt`.

## Integration Points
`xe_gt.c` is the main consumer. PF config and control modules are reached indirectly through the implementation.

## Risks
The disabled-IOV stubs do not include `xe_gt_sriov_pf_wait_ready` or sanitize stubs in the visible snippet, so callers must be gated consistently by build configuration and symbols. PF-only functions assume the caller already checked PF mode.

## Test and Build Signals
Compilation in both PCI IOV and non-IOV configs validates stub coverage. Runtime validation is PF init/restart behavior only in IOV builds.
