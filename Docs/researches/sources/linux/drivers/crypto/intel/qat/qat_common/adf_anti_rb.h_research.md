# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_anti_rb.h

## Purpose
This header defines the anti-rollback interface and status model. It names the secure-version query commands, exposes the retry delay and status bits, and defines `adf_anti_rb_hw_data`, which families fill to describe their anti-rollback support.

## Important APIs/Data Structures
Important data is `enum anti_rb`, the `ADF_SVN_*` status constants, and `struct adf_anti_rb_hw_data` with its enable callback, register offset, and retry counter.

## Control Flow
There is no runtime flow in the header. The paired source and gen6 hw-data use these definitions to coordinate register checks and admin SVN commands.

## Dependencies
It depends on basic kernel types and is consumed by the anti-rollback implementation and family hw-data.

## Integration Points
It is the type-level contract between family-specific anti-rollback description and common anti-rollback enforcement.

## Risks
The main risk is stale status semantics or offset assumptions, because both affect security-state interpretation rather than just observability.

## Test/Build Signals
Signals are successful compilation and consistent use across hw-data and admin code. There are no tests in the header.
