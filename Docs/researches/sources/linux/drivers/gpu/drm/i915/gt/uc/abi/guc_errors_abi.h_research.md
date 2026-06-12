# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_errors_abi.h

## Purpose
This header enumerates firmware response, GuC load, and boot ROM status codes used to interpret GuC failures and progress.

## Important APIs/Data Structures
`enum intel_guc_response_status` covers generic command responses such as success, unsupported, missing attributes, and decryption failures. `enum intel_guc_load_status` tracks GuC loader and init milestones. `enum intel_bootrom_load_status` tracks boot ROM key, RSA, WOPCM, load-location, jump, RC6, MPU, and exception failures.

## Control Flow
There is no executable control flow. Diagnostic and load-status code reads firmware status registers or response payloads and maps numeric codes to these enums.

## Dependencies
The header has no external includes beyond normal C enum support.

## Integration Points
GuC firmware load, debugfs/status dumping, error reporting, and response decoding use these values to provide meaningful diagnostics.

## Risks
Values are ABI-defined by firmware and boot ROM. Mislabeling a code can mislead failure triage or cause wrong recovery decisions.

## Test/Build Signals
Build signal is successful inclusion by status reporting code. Runtime signals are status dumps that match expected boot/load phases and actionable errors on failure.
