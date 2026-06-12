# Research: sources/linux/security/lockdown/lockdown.c

## Purpose
This file implements the lockdown LSM. It tracks a global lockdown level, answers `locked_down` LSM hook checks, parses the `lockdown=` early parameter, and exposes a securityfs control file.

## Important APIs/Data Structures
- `kernel_locked_down` stores the current global `enum lockdown_reason` threshold.
- `lockdown_levels[]` maps the user-visible securityfs states to none, integrity, and confidentiality.
- `lock_kernel_down()` raises the lockdown level and refuses lowering.
- `lockdown_hooks[]` registers the `locked_down` hook.
- `lockdown_ops` implements securityfs read/write behavior.

## Control Flow
The early parameter accepts `integrity` or `confidentiality` and raises the level. Initialization applies forced Kconfig defaults and registers the hook. `lockdown_is_locked_down()` denies operations whose reason is at or below the active threshold and rate-limits notices. The securityfs file prints the available modes with the current one bracketed and accepts writes that raise the mode.

## Dependencies
The file depends on the LSM hook framework, `lockdown_reasons[]` from the security core headers, securityfs, early parameter parsing, and UAPI LSM IDs.

## Integration Points
The LSM may be registered through `DEFINE_EARLY_LSM` or `DEFINE_LSM` depending on `CONFIG_SECURITY_LOCKDOWN_LSM_EARLY`. The securityfs file is created at core initcall time as `lockdown`.

## Risks
Lockdown is monotonic: once raised, it cannot be lowered. Invalid reason values are treated as denial. The global state affects all callers, so writes to securityfs have system-wide impact.

## Test/Build Signals
Tests should cover boot parameter parsing, forced Kconfig defaults, securityfs read formatting, securityfs writes that raise but cannot lower mode, and hook denials for integrity/confidentiality reasons. Build should cover early and non-early LSM variants.
