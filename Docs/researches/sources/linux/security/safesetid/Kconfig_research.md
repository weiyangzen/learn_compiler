# Research: sources/linux/security/safesetid/Kconfig

## Purpose
This Kconfig file defines the SafeSetID LSM option. SafeSetID constrains `setuid`, `setgid`, and related capability use according to system-wide UID/GID allowlists.

## Important APIs/Data Structures
- `SECURITY_SAFESETID` enables the LSM.
- It depends on `SECURITY`, selects `SECURITYFS`, and defaults to disabled.

## Control Flow
The file is declarative. Enabling the symbol builds the SafeSetID objects and ensures securityfs support for policy files.

## Dependencies
SafeSetID requires the generic security framework and securityfs for runtime policy configuration.

## Integration Points
The symbol is consumed by `safesetid/Makefile` and the built LSM registers hooks plus securityfs files.

## Risks
Enabling the module without a correct allowlist can block or kill privileged processes that attempt disallowed ID transitions. Because it constrains CAP_SETUID/CAP_SETGID side uses, user namespace mapping workflows can be affected.

## Test/Build Signals
Builds should verify the object is linked only when enabled and that securityfs is selected. Runtime tests need policy loading and transition checks.
