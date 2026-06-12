# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_errors_abi.h

## Purpose
This header centralizes GuC response, GuC load-status, and boot ROM load-status error values so host code can interpret firmware failures consistently.

## Important APIs/data structures
- `enum xe_guc_response` defines general GuC command response codes such as success, no attribute table, generic error, unsupported action, invalid parameters, and specific submission failures.
- `enum xe_guc_load_status` enumerates GuC firmware load and uKernel handoff states.
- `enum xe_bootrom_load_status` enumerates boot ROM phases and failures including RSA, CSS, uKernel header, DMA, and authentication statuses.

## Control flow
There is no code flow. GuC load and command paths read status registers or response messages, map numeric values to these enums, and then report or branch on the decoded reason.

## Dependencies
The header has no includes. Consumers only need C enum support and the GuC status values supplied by firmware or hardware registers.

## Integration points
It integrates firmware loading, GuC initialization diagnostics, command submission error handling, and user-visible debug output. The values are used when decoding failures from GuC firmware and boot ROM.

## Risks
These numeric values are firmware ABI. Reordering or changing them would corrupt diagnostics. Some values are failure states and some are progress states, so callers must know whether they are interpreting a terminal error or an intermediate load phase.

## Test/build signals
Build coverage is any GuC loader or command parser including the enum names. Runtime signals include meaningful logs for GuC load failures and correct branching for command responses such as busy, unsupported, or invalid parameters.
