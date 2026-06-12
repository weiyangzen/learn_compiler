# Research: sources/linux/drivers/net/ipa/ipa_resource.h

## Purpose
`ipa_resource.h` declares the IPA resource configuration API used to assign internal hardware resource limits to endpoint resource groups.

## Important APIs/Data Structures
The header forward-declares `struct ipa` and `struct ipa_resource_data`, and declares `ipa_resource_config()`. Its documentation states there is no matching deconfig function.

## Control Flow
The main driver calls `ipa_resource_config()` during hardware configuration while IPA power and registers are available. The operation is one-way for the current driver lifetime.

## Dependencies
The header itself has no includes beyond guards. Implementation depends on platform resource data, register helpers, IPA MMIO state, and group count constants.

## Integration Points
`ipa_main.c` is the direct caller. Endpoint data uses resource group IDs that are meaningful only after this resource configuration is programmed.

## Risks
Because no teardown exists, callers cannot use this API for temporary limits without a full hardware reset or overwrite logic. Documentation says return is boolean-like but the function actually returns `0` or negative errno.

## Test/Build Signals
Compile signals are limited to prototype use. Runtime signal is `ipa_config()` failing with `-EINVAL` when resource data is invalid.
