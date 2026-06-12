# Research: sources/linux/include/cxl/features.h

## Purpose
This header defines CXL feature UUIDs, feature capability state, and setup hooks for kernel-managed CXL features and firmware-control integration.

## Important APIs and Data Structures
Feature UUID macros identify patrol scrub, ECS, soft/hard PPR, cacheline sparing, row sparing, bank sparing, and rank sparing. `enum cxl_features_capability` records none/read-only/read-write support. `struct cxl_features_state` points back to `cxl_dev_state` and stores discovered feature entries, including user-visible counts.

## Control Flow
CXL device setup calls `devm_cxl_setup_features()` to discover feature commands and populate feature state. Optional `devm_cxl_setup_fwctl()` registers firmware-control access. `to_cxlfs()` retrieves feature state from device state when configured; stubs return null or `-EOPNOTSUPP` when disabled.

## Dependencies
The header depends on UUID support, firmware-control support, and UAPI CXL feature definitions.

## Integration Points
CXL mailbox, memdev, sysfs/fwctl, and feature-management code use this state to expose and control device features.

## Risks
Feature capability must reflect mailbox command support and policy; exposing write controls for read-only features would be unsafe. Feature entry flexible-array sizing uses `__counted_by`, so allocation sizes must match discovered counts.

## Test and Build Signals
Signals include CXL feature builds on/off, feature discovery over mailbox, fwctl registration tests, UUID matching for known features, and stub behavior returning `-EOPNOTSUPP` when disabled.
