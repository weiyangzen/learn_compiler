# Research: sources/linux/security/ipe/audit.h
## Purpose
This header declares the public audit helpers used by the IPE subsystem.

## Important APIs/Data Structures
- Declares access-decision, policy-load, policy-activation, and enforcement-state audit functions.
- Pulls in `policy.h` for policy and rule types; `eval.h` forward usage is satisfied by including modules.

## Control Flow
No executable control flow is present; this is an interface header.

## Dependencies
It depends on IPE policy structures and is consumed by evaluation, policy, and securityfs code.

## Integration Points
`eval.c`, `fs.c`, `policy.c`, and `policy_fs.c` use these declarations to keep audit behavior centralized in `audit.c`.

## Risks
Prototype changes must be synchronized with all IPE callers. Including policy definitions here can increase rebuild coupling.

## Test/Build Signals
A normal IPE build validates the header. Runtime audit signals are covered by `audit.c` behavior.
