# Research: sources/linux/include/linux/securebits.h

## Purpose
This header wraps the uapi securebits definitions and provides a kernel helper for testing securebits in the current credentials.

## Important APIs/Data Structures
It includes `uapi/linux/securebits.h`, which supplies securebits constants and `issecure_mask()`. The key macro is `issecure(X)`, which checks the requested securebit mask against `current_cred_xxx(securebits)`.

## Control Flow
Credential and capability code uses `issecure(X)` to branch on current-task securebits, such as restrictions on setuid fixups or retaining capabilities. The macro expands directly to a mask test against current credentials.

## Dependencies
The file depends on uapi securebits definitions and on the current-credential access macro being available in including contexts.

## Integration Points
It integrates capability logic, credential transitions, and prctl-controlled securebits state with kernel code that needs quick current-task policy checks.

## Risks
Because `issecure(X)` implicitly reads current credentials, it is only suitable where current-task context is intended. Passing a raw bit instead of a securebit index expected by `issecure_mask()` would produce wrong results.

## Test/Build Signals
Build signals are mostly from capability and credential code including this header. Runtime signals include correct behavior of securebits-related prctl operations and capability retention or restriction tests.
