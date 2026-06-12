# Research: sources/linux/security/lockdown/Kconfig

## Purpose
This Kconfig file defines the lockdown LSM and its default boot mode options. Lockdown provides coarse restrictions on kernel modification and kernel data disclosure.

## Important APIs/Data Structures
- `SECURITY_LOCKDOWN_LSM` enables the lockdown LSM and selects module signatures when modules are enabled.
- `SECURITY_LOCKDOWN_LSM_EARLY` places lockdown in the early LSM list.
- The `LOCK_DOWN_KERNEL_FORCE_*` choice selects default none, integrity, or confidentiality lockdown.

## Control Flow
The configuration determines whether `lockdown.o` is built, whether its `DEFINE_*_LSM` registration is early, and what default lockdown level `lockdown.c` applies during initialization.

## Dependencies
All options depend on the generic security framework. Module signing is selected when module support exists.

## Integration Points
The symbols are consumed by `lockdown/Makefile` and preprocessor checks in `lockdown.c`.

## Risks
Forcing integrity or confidentiality lockdown by default can disable legitimate runtime kernel modification or inspection workflows. Disabling early mode can leave early boot parameters outside lockdown coverage.

## Test/Build Signals
Build configurations should verify normal versus early LSM registration and each default lockdown choice. Runtime tests should inspect `/sys/kernel/security/lockdown` when securityfs is available.
