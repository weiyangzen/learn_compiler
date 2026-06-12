# Research: sources/linux/security/safesetid/Makefile

## Purpose
This Makefile builds the SafeSetID LSM composite object when `CONFIG_SECURITY_SAFESETID` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_SECURITY_SAFESETID) := safesetid.o` includes the module object.
- `safesetid-y := lsm.o securityfs.o` links hook implementation and policy filesystem support.

## Control Flow
There is no runtime control flow. The build system combines `lsm.o` and `securityfs.o` into `safesetid.o` when configured.

## Dependencies
The Makefile depends on the `SECURITY_SAFESETID` Kconfig symbol.

## Integration Points
The resulting object provides the LSM hook registration and the securityfs policy interface.

## Risks
Omitting either component would produce an incomplete LSM: hooks without policy loading or policy files without enforcement.

## Test/Build Signals
With SafeSetID enabled, both `lsm.o` and `securityfs.o` should be compiled into `safesetid.o`. With it disabled, neither should be linked.
