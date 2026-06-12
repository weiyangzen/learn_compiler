# Research: sources/linux/drivers/acpi/arm64/ffh.c

## Purpose
This file implements arm64-specific support for ACPI FFH operation regions by translating FFH requests into SMCCC fast calls.

## Important APIs/data structures
- `struct acpi_ffh_data` stores FFH metadata plus the selected 32-bit and 64-bit SMCCC invocation functions.
- `acpi_ffh_address_space_arch_setup()` allocates and initializes the per-region context.
- `acpi_ffh_address_space_arch_handler()` validates and dispatches the actual FFH call.

## Control flow
- Setup requires SMCCC v1.2 or later and a valid SMC/HVC conduit; it then allocates context, chooses the proper invocation functions, copies the ACPI FFH info, and returns the region context.
- The handler selects a 32-bit call path when `offset == 0` and a 64-bit path when `offset == 1`.
- Each path validates fast-call semantics, owner namespace, call width, and payload length before invoking SMCCC and copying the result back into the region buffer.
- Any unsupported offset or invalid function ID returns `AE_ERROR`.

## Dependencies
- Depends on ACPI FFH support, SMCCC version/conduit helpers, and slab allocation.

## Integration points
- Used by the ACPI interpreter when evaluating FFH operation regions on arm64 platforms.
- Complements `cpuidle.c`, where FFH is also relevant to ACPI low-power interfaces, but this file is generic FFH transport rather than idle-specific logic.

## Risks
- Security-sensitive validation is concentrated here: owner filtering and fast-call restrictions prevent arbitrary SMCCC use through ACPI.
- Firmware or AML expecting unsupported SMCCC versions or offsets will fail cleanly with `AE_ERROR`/`-EOPNOTSUPP`.

## Test/build signals
- Build inclusion depends on `CONFIG_ACPI_FFH`.
- Runtime errors are explicit for invalid conduit or rejected function IDs; successful behavior is visible only through working FFH AML interactions.
