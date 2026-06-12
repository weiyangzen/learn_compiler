# Research: sources/linux/security/loadpin/loadpin.c

## Purpose
This file implements the LoadPin LSM. It restricts kernel-mediated file loads, such as modules, firmware, kexec images, and policy files, to the first filesystem used for such loads, with optional dm-verity trust exceptions.

## Important APIs/Data Structures
- `enforce` controls whether policy violations deny loads or only log them.
- `pinned_root` stores the superblock selected by the first load.
- `ignore_read_file_id[]` records read-file types excluded by the `exclude=` module parameter.
- `loadpin_hooks[]` registers `sb_free_security`, `kernel_read_file`, and `kernel_load_data` hooks.
- Under `CONFIG_SECURITY_LOADPIN_VERITY`, trusted dm-verity root digests are populated through the `dm-verity` securityfs ioctl.

## Control Flow
`loadpin_check()` ignores excluded IDs, denies NULL-file old APIs when enforcing, pins the first loaded file's superblock, and then allows only the pinned superblock or trusted dm-verity block devices. `loadpin_sb_free_security()` invalidates or clears the pinned root on unmount depending on enforcement. Initialization parses exclusions, registers sysctl support when enabled, and adds LSM hooks. The verity path reads a digest file from the pinned root, validates a required header, parses hex digests, and installs them into the dm-verity trusted list.

## Dependencies
The file depends on kernel read-file/load-data hooks, LSM registration, mount and block-device state, sysctl, securityfs, dm-verity LoadPin helpers, and UAPI ioctl definitions.

## Integration Points
LoadPin is registered with `DEFINE_LSM(loadpin)`. The optional securityfs file `loadpin/dm-verity` is created through `initcall_fs`. Runtime configuration uses `loadpin.enforce`, `loadpin.exclude`, and `kernel/loadpin/enforce` sysctl when available.

## Risks
The first load determines global pinning, so early boot load order is security-critical. Unmounting the pinned root while enforcing permanently blocks later loads. The digest parser intentionally blocks future attempts after corrupt input, so provisioning mistakes are sticky until reboot.

## Test/Build Signals
Coverage should include first-root pinning, excluded read IDs, old init_module NULL-file behavior, enforcing versus permissive mode, sysctl writes only when the root is writable, unmount handling, and verity digest parsing/ioctl failures. Build variants should include `CONFIG_SECURITY_LOADPIN_VERITY` on and off.
