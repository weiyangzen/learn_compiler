# Research: sources/linux/security/ipe/ipe.h
## Purpose
This internal header provides IPE-wide logging prefix, enabled-state declaration, LSM blob accessors, and securityfs initialization declaration.

## Important APIs/Data Structures
- `pr_fmt` is set to prefix messages with `ipe:`.
- Declares `ipe_enabled`.
- Declares `ipe_sb()`, optional `ipe_bdev()`, optional `ipe_inode()`, and `ipe_init_securityfs()`.

## Control Flow
No executable control flow is present.

## Dependencies
The header depends on LSM hook types and conditional IPE trust-provider configuration.

## Integration Points
Most IPE source files include this header for shared subsystem declarations and logging behavior.

## Risks
Conditional accessor declarations must stay aligned with blob size definitions and callers. Logging prefix changes affect diagnostics and audit-adjacent messages.

## Test/Build Signals
A full IPE build with each optional provider validates the header. Runtime signals are successful blob access through the declared functions.
