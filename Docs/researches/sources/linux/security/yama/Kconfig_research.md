# Research: sources/linux/security/yama/Kconfig

## Purpose
Defines the `SECURITY_YAMA` configuration option for enabling the Yama stacked LSM.

## Important APIs/Data Structures
The single Kconfig symbol is `SECURITY_YAMA`, a boolean dependent on `SECURITY` and defaulting to disabled.

## Control Flow
When selected, the security build includes Yama; otherwise no Yama object is built. Help text describes ptrace-scope restrictions and stacking behavior.

## Dependencies
Depends on the top-level Linux security framework being enabled.

## Integration Points
Feeds `security/yama/Makefile` through `CONFIG_SECURITY_YAMA` and makes the Yama LSM available for kernel LSM initialization.

## Risks
Because it defaults to `n`, ptrace hardening is absent unless a defconfig or integrator explicitly selects it. Documentation path must stay aligned with the admin guide.

## Test/Build Signals
Config signal is `CONFIG_SECURITY_YAMA=y`. Build signal is `security/yama/yama.o` being included.
