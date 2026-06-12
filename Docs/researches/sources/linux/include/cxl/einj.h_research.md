# Research: sources/linux/include/cxl/einj.h

## Purpose
This header declares CXL EINJ error-injection helpers and provides stubs when ACPI EINJ CXL support is disabled.

## Important APIs and Data Structures
Functions include `einj_cxl_available_error_type_show()`, `einj_cxl_inject_error()`, `einj_cxl_inject_rch_error()`, and `einj_cxl_is_initialized()`. The enabled path operates on PCI devices, RCH base addresses, and seq_file output; the disabled path returns `-EOPNOTSUPP` or false.

## Control Flow
Debugfs or test code checks initialization, displays supported error types, and injects CXL errors against a downstream port or restricted host RCRB address. If support is not configured, inline stubs fail without side effects.

## Dependencies
The header depends on errno, Linux integer types, PCI device declarations, and seq_file declarations.

## Integration Points
CXL RAS/debug/testing code uses these helpers to route ACPI EINJ operations to CXL devices or RCH paths.

## Risks
Error injection is destructive test functionality and must be gated by config and caller policy. Callers must handle `-EOPNOTSUPP` and avoid assuming EINJ state exists.

## Test and Build Signals
Signals include builds with and without CXL EINJ support, debugfs available-error output, successful controlled injection on test hardware, and correct stub behavior when disabled.
