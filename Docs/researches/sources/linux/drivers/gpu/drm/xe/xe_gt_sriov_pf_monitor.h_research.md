# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.h

## Purpose
Declares PF GT monitoring APIs for adverse event accounting and FLR cleanup.

## Important APIs/data structures
Provides `xe_gt_sriov_pf_monitor_flr`, `xe_gt_sriov_pf_monitor_print_events`, and conditionally `xe_gt_sriov_pf_monitor_process_guc2pf`.

## Control flow
GuC event dispatchers call `process_guc2pf`; PF FLR control calls `flr`; debugfs calls `print_events`.

## Dependencies
Uses Linux type/error headers and forward-declares `struct xe_gt` and `struct drm_printer`.

## Integration points
Sits between GuC event routing, PF control FLR cleanup, and PF debugfs event reporting.

## Risks
When PCI IOV is disabled the event processor returns `-EPROTO`, so callers must not treat it as functional.

## Test/build signals
Build with and without `CONFIG_PCI_IOV` to validate the conditional interface.
