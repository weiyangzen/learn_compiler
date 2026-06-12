# Research: sources/linux/security/loadpin/Kconfig

## Purpose
This Kconfig file defines configuration switches for the LoadPin LSM, which pins kernel file loads to a first filesystem and optionally allows trusted dm-verity-backed exceptions.

## Important APIs/Data Structures
- `SECURITY_LOADPIN` enables the module and depends on `SECURITY` and `BLOCK`.
- `SECURITY_LOADPIN_ENFORCE` selects boot-time enforcement and accounts for module compression constraints.
- `SECURITY_LOADPIN_VERITY` enables the dm-verity trusted digest interface and depends on built-in `DM_VERITY` plus `SECURITYFS`.

## Control Flow
Kconfig choice is declarative. Enabling `SECURITY_LOADPIN` causes `loadpin.o` to be built. `SECURITY_LOADPIN_ENFORCE` changes the initial value of enforcement in `loadpin.c`. `SECURITY_LOADPIN_VERITY` enables securityfs and trusted digest code in `loadpin.c`.

## Dependencies
The options depend on the generic security framework, block-device support, module decompression compatibility, dm-verity, and securityfs.

## Integration Points
These symbols are consumed by `loadpin/Makefile` and `loadpin.c` through `CONFIG_SECURITY_LOADPIN*` conditionals.

## Risks
Enabling enforcement on systems that load modules, firmware, policy, or kexec images from multiple filesystems can break boot or runtime loading. The verity option depends on correct trusted digest provisioning.

## Test/Build Signals
Build matrix should cover LoadPin disabled, enabled but non-enforcing, enforcing at boot, and verity-enabled configurations. Kconfig dependency checks guard unsupported combinations such as compressed modules without kernel decompression.
