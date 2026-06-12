# Research: sources/linux/security/lockdown/Makefile

## Purpose
This Makefile includes the lockdown LSM implementation in the kernel build when configured.

## Important APIs/Data Structures
- `obj-$(CONFIG_SECURITY_LOCKDOWN_LSM) += lockdown.o` is the only build rule.

## Control Flow
There is no runtime control flow. The object is linked when `CONFIG_SECURITY_LOCKDOWN_LSM` resolves to enabled.

## Dependencies
The rule depends on `SECURITY_LOCKDOWN_LSM` from the lockdown Kconfig file.

## Integration Points
The resulting object contributes the lockdown LSM registration and securityfs file creation.

## Risks
The build rule is minimal; only symbol drift between Kconfig and Makefile would break inclusion.

## Test/Build Signals
With lockdown enabled, `lockdown.o` should be linked. With lockdown disabled, no lockdown hook or securityfs mode file should be present.
