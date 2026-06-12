# Research: sources/linux/drivers/staging/media/atomisp/include/hmm/hmm_common.h

## Purpose
This header provides shared diagnostic and guard macros for atomisp HMM and BO code. It centralizes simple equality, inequality, null-check, return, and goto patterns with `dev_err()` logging.

## Important APIs and Data Structures
There are no data structures. The important macros are `HMM_BO_NAME`, `var_equal_return()`, `var_equal_return_void()`, `var_equal_goto()`, `var_not_equal_goto()`, `check_null_return()`, and `check_null_return_void()`.

## Control Flow
The macros evaluate a condition, log an error through `dev_err(atomisp_dev, ...)`, and either return a value, return void, or jump to a label. The `check_null_*` helpers are thin wrappers around the equality macros for NULL pointer validation.

## Dependencies
The macros assume a visible `atomisp_dev` device pointer in the including translation unit. They rely on kernel-style variadic macros and `dev_err()`, but this header itself does not include the device header that declares those names.

## Integration Points
`hmm_bo.h` builds higher-level BO validation macros on top of this header, such as checking BO device pointers and BO status bits. HMM implementation files can use these macros to keep error handling consistent across allocation, mapping, and cleanup paths.

## Risks
The macros reference `atomisp_dev` implicitly, which makes include order and translation-unit context important. Arguments can be evaluated inside macro conditions, so callers should avoid side effects. Heavy use of goto/return macros can obscure control flow and can make resource cleanup harder to audit if labels are not structured consistently.

## Test and Build Signals
Build signals include all including HMM/BO implementation files having a suitable `atomisp_dev` symbol and valid cleanup labels for goto macros. Runtime signals are visible `dev_err()` messages on guard failures and correct early-return or cleanup behavior when NULL pointers or unexpected status bits are encountered.
