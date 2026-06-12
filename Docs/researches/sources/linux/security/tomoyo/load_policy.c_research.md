# Research: sources/linux/security/tomoyo/load_policy.c

## Purpose
`load_policy.c` implements the optional userspace policy loader trigger. When TOMOYO sees a configured activation program, typically init, it synchronously runs the configured TOMOYO policy loader so userspace can populate securityfs policy before Mandatory Access Control is activated.

## Important APIs and Data Structures
- `tomoyo_load_policy()` is the exported entry point. It checks whether policy is already loaded, matches the activation trigger, validates the loader path, invokes it, and then calls `tomoyo_check_profile()`.
- Boot parameters `TOMOYO_loader=` and `TOMOYO_trigger=` are parsed by `tomoyo_loader_setup()` and `tomoyo_trigger_setup()`.
- `tomoyo_policy_loader_exists()` resolves the loader path with `kern_path()` before activation and emits a non-activation message if missing.
- Static state includes `tomoyo_loader`, `tomoyo_trigger`, and a local static `done` flag in `tomoyo_load_policy()`.

## Control Flow
- If `CONFIG_SECURITY_TOMOYO_OMIT_USERSPACE_LOADER` is not set, the file compiles the userspace loader path.
- Early boot command-line parsing may override default loader and trigger paths.
- `tomoyo_load_policy(filename)` returns immediately if policy has already loaded, this loader has already run, or `filename` is not the activation trigger.
- If the loader exists, TOMOYO marks `done`, runs `call_usermodehelper()` with `UMH_WAIT_PROC`, then validates loaded profiles with `tomoyo_check_profile()`.

## Dependencies
- Depends on `common.h` for `tomoyo_policy_loaded` and `tomoyo_check_profile()`.
- Uses kernel path lookup, path release, boot `__setup`, logging, and usermode helper APIs.
- Uses Kconfig defaults `CONFIG_SECURITY_TOMOYO_POLICY_LOADER` and `CONFIG_SECURITY_TOMOYO_ACTIVATION_TRIGGER`.

## Integration Points
- Exec transition code should call `tomoyo_load_policy()` with the executable path before or around activation-trigger execution.
- The external loader writes policy through the securityfs handlers implemented in `common.c`.
- If userspace loading is omitted, built-in policy loading in `common.c` calls `tomoyo_check_profile()` instead.

## Risks
- Missing loader path leaves MAC inactive and logs that activation is skipped.
- The `done` flag prevents repeated attempts even if the helper fails after being invoked.
- The loader runs synchronously during execution of the trigger program, so long-running or blocked loaders delay boot.
- Loader and trigger string comparisons are exact; path normalization mismatches can prevent activation.

## Test and Build Signals
- Build signals depend on `CONFIG_SECURITY_TOMOYO_OMIT_USERSPACE_LOADER`; this file's main logic is excluded when that option is set.
- Boot tests should cover default trigger, overridden `TOMOYO_loader=`, overridden `TOMOYO_trigger=`, missing loader, and successful helper execution.
- Runtime signals include the `Calling <loader> to load policy` log followed by `tomoyo_check_profile()` activation messages.
