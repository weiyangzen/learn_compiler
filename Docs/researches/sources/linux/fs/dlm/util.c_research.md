# Research: sources/linux/fs/dlm/util.c

## Purpose
This file normalizes selected errno values for DLM wire protocol use and converts them back to local kernel errno values.

## Important APIs/Data Structures
The public APIs are `to_dlm_errno()` and `from_dlm_errno()`. Internal constants define stable numeric values for higher errno codes such as `EDEADLK`, `EBADR`, `EBADSLT`, `EPROTO`, `EOPNOTSUPP`, `ETIMEDOUT`, and `EINPROGRESS`.

## Control Flow
Each function is a switch mapping known negative errno values to or from fixed DLM protocol numbers. Unknown values pass through unchanged.

## Dependencies
It depends on standard Linux errno constants and DLM recovery/message code using negative error returns in packet fields.

## Integration Points
Requestqueue logging converts saved message results back to local errno values. Lock and recovery message packing can use these helpers to avoid architecture-dependent higher errno numbers on the wire.

## Risks
Only selected errno values are normalized; adding new on-wire errors above the portable range requires extending both mappings. Passing unknown values through assumes both peers agree on those errno numbers.

## Test/Build Signals
Build signals include errno constants being available. Runtime signals include consistent lock result/error interpretation across architectures, especially for deadlock, timeout, unsupported operation, and in-progress cases.
