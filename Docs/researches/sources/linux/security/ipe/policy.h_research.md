# Research: sources/linux/security/ipe/policy.h
## Purpose
This header defines IPE policy language enums and in-kernel policy object structures.

## Important APIs/Data Structures
- `enum ipe_op_type` lists operations: execute, firmware, kernel module, kexec image/initramfs, policy, and X.509 certificate.
- `enum ipe_action_type` defines allow/deny.
- `enum ipe_prop_type` defines boot, dm-verity, and fs-verity properties.
- `struct ipe_prop`, `struct ipe_rule`, `struct ipe_op_table`, `struct ipe_parsed_policy`, and `struct ipe_policy` represent parsed and stored policies.
- Declares lifecycle and activation APIs plus `ipe_policy_lock`.

## Control Flow
No executable control flow is present, but enum ordering is used by parser, evaluator, and audit tables.

## Dependencies
The header depends on Linux list, type, and fs structures.

## Integration Points
All IPE modules consume these definitions: parser creates them, evaluator reads them, audit prints them, policyfs exposes them, and policy lifecycle code owns them.

## Risks
Enum/table ordering must remain synchronized with parser tokens and audit name arrays. Adding a property requires parser, evaluator, audit, test, and documentation updates.

## Test/Build Signals
Build coverage across all IPE files validates structural compatibility. Parser KUnit tests and runtime policy evaluation validate enum semantics.
