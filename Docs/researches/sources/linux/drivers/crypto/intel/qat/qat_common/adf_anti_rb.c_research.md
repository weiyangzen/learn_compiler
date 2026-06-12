# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_anti_rb.c

## Purpose
This file implements the common anti-rollback runtime check and very thin wrappers around firmware SVN query/commit commands. Its substantive job is to read the family-provided SVN-check CSR, interpret the status, and enforce bounded retry behavior.

## Important APIs/Data Structures
Important APIs are `adf_anti_rb_check()`, `adf_anti_rb_query()`, and `adf_anti_rb_commit()`. The important data comes from `adf_anti_rb_hw_data` inside `adf_hw_device_data`, especially the family enable callback and the register offset.

## Control Flow
The main path is `adf_anti_rb_check()`: locate the live device from `pci_dev`, skip if anti-rollback is not enabled, read the PMISC SVN status, and return success, `-EAGAIN`, `-EIO`, `-ETIMEDOUT`, or `-EINVAL` based on the status and retry budget.

## Dependencies
It depends on the common admin secure-version helpers, PMISC CSR access, and family-provided anti-rollback metadata initialized by hw-data code.

## Integration Points
It is the enforcement layer between family hardware/firmware anti-rollback support and the rest of the common stack.

## Risks
The main risks are misclassified status due to bad offsets or stale status semantics, and caller misuse of the `-EAGAIN` retry result.

## Test/Build Signals
Signals are explicit error logs on failure and bounded retry behavior on transient status. There are no self-tests.
