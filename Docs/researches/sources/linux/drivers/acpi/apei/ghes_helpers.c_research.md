# Research: sources/linux/drivers/acpi/apei/ghes_helpers.c

## Purpose
This helper file validates CXL protocol-error CPER sections and converts them into the work-item format consumed by GHES/CXL deferred handling.

## Important APIs/data structures
- `cxl_cper_sec_prot_err_valid()` validates `struct cxl_cper_sec_prot_err`.
- `cxl_cper_setup_prot_err_work_data()` copies protocol error metadata and extracts the trailing RAS capability register block into `struct cxl_cper_prot_err_work_data`.

## Control flow
- Validation checks required valid bits, exact RAS capability length, and agent-type-specific serial number expectations.
- Work-data setup switches on `agent_type`, copies the protocol-error header, derives the DVSEC and capability subranges from the variable-length payload, and maps CPER severity to AER severity.

## Dependencies
- Uses printk ratelimited helpers, PCIe AER severity conversion, and CXL event/register definitions.
- Called from `ghes.c` before CXL protocol-error work is queued.

## Integration points
- Exported via `EXPORT_SYMBOL_GPL` so other CXL/GHES code can share one validation/conversion policy.
- Complements but does not schedule work; queue ownership remains in `ghes.c`.

## Risks
- The code assumes the caller passes a buffer large enough for the copied structures once basic validation has succeeded.
- Unsupported `agent_type` values hard-fail, which is correct but can hide new firmware encodings until the kernel is updated.

## Test/build signals
- Runtime validation failures emit ratelimited error/warn messages such as invalid agent type, missing log, or unexpected RAS capability size.
- Successful operation is implicit in downstream work items being populated and consumed.
