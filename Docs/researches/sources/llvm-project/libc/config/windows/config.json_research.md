# Research: sources/llvm-project/libc/config/windows/config.json

## Purpose
Configures Windows-specific printf behavior for LLVM libc.

## Important APIs/data structures
The JSON sets `LIBC_CONF_PRINTF_DISABLE_WIDE` to `true`, with documentation stating that wide character handling is disabled for printf and related functions.

## Control flow
Configuration processing reads the static flag and compiles printf support accordingly.

## Dependencies
Depends on the LLVM libc config parser and printf implementation honoring the disable-wide option.

## Integration points
Applies to Windows entrypoints involving stdio/formatting and should align with Windows header exposure.

## Risks
Wide-character printf conversions may be unavailable even if users expect them on Windows. Tests must account for the explicit disabled behavior.

## Test/build signals
Windows printf tests should verify narrow formatting and either skip or expect disabled wide conversions.
