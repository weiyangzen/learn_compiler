# Research: sources/linux/drivers/acpi/arm64/init.c

## Purpose
This file is the arm64 ACPI architecture-level init dispatcher for the local driver subset.

## Important APIs/data structures
- `acpi_arch_init()` is the only function and acts as the orchestration hook.

## Control flow
- `acpi_arch_init()` conditionally invokes `acpi_agdi_init()`, `acpi_apmt_init()`, `acpi_iort_init()`, and `acpi_amba_init()` based on `IS_ENABLED()` checks.
- There is no local error aggregation; each subsystem is responsible for its own logging and failure handling.

## Dependencies
- Depends on the declarations in `init.h`, core ACPI init sequencing, and the associated Kconfig options.

## Integration points
- Serves as the central point connecting arm64 ACPI arch setup with optional AGDI, APMT, IORT, and AMBA enumeration support.

## Risks
- Ordering is fixed: AGDI, then APMT, then IORT, then AMBA. If an added subsystem ever depends on another’s side effects, this file becomes the coordination point.
- Since failures are not surfaced upward here, missing functionality can be silent unless the individual subsystem logs clearly.

## Test/build signals
- Build success requires all referenced initializers to be available under the corresponding config combinations.
- Runtime confirmation comes indirectly from the initialization logs and devices created by each delegated subsystem.
