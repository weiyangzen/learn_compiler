# Research: sources/linux/include/linux/fips.h

## Purpose
This header exposes the kernel FIPS mode flag and failure notification hook.

## Important APIs/Data Structures
`fips_enabled` aliases `system_fips_mode()` so callers can check whether the kernel is operating in FIPS mode. `fips_fail_notify()` reports FIPS-related failures.

## Control Flow
Consumers check `fips_enabled` before allowing non-FIPS behavior or call `fips_fail_notify()` when a FIPS integrity/self-test failure occurs.

## Dependencies
The header itself has no includes and relies on `system_fips_mode()` being declared through the broader kernel include context.

## Integration Points
Cryptographic self-tests, module integrity paths, and policy checks integrate through this FIPS status and notification interface.

## Risks
Treating the macro as a mutable variable would be wrong; it expands to a status query. Missing notifications can hide FIPS policy violations.

## Test/Build Signals
Build signals are crypto and integrity code using the macro. Runtime signals include booting with FIPS mode enabled, crypto self-test failure injection, and policy checks rejecting non-compliant operation.
