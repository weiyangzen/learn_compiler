# Research: sources/linux/security/keys/Makefile
## Purpose
This Makefile selects core key management objects and optional key feature objects based on Kconfig.

## Important APIs/Data Structures
- `obj-y` lists core key management files always built when the directory is included.
- Conditional objects add compat syscall support, proc/sysctl interfaces, persistent keyrings, DH operations, public-key keyctl operations, big keys, trusted keys, and encrypted keys.
- `compat-obj-$(CONFIG_KEY_DH_OPERATIONS)` ensures compat DH glue is built only when both compat and DH operations are relevant.

## Control Flow
The kernel build system expands the conditional object lists according to configuration and descends into trusted/encrypted key subdirectories when enabled.

## Dependencies
It depends on Kconfig symbols from `security/keys/Kconfig` and subdirectory Makefiles.

## Integration Points
Files in this work item enter the build through `CONFIG_BIG_KEYS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_COMPAT`, and `CONFIG_ENCRYPTED_KEYS`.

## Risks
Incorrect object gating can expose syscalls without implementations or omit required compat glue. Subdirectory inclusion must match feature symbols.

## Test/Build Signals
Build matrix coverage with compat and DH enabled/disabled, big keys enabled, encrypted keys enabled, and trusted keys enabled validates object selection.
