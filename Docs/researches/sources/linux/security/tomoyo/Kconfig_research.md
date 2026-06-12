# Research: sources/linux/security/tomoyo/Kconfig

## Purpose

`Kconfig` defines build-time configuration for TOMOYO Linux, a pathname-based Linux Security Module. It controls whether TOMOYO is compiled, what support subsystems are selected, default in-kernel limits for learning and audit logs, how policy loading is triggered, and whether insecure built-in fuzzing settings are allowed.

## Important APIs and Data Structures

- `config SECURITY_TOMOYO` is the main boolean feature. It depends on `SECURITY` and `NET`, selects `SECURITYFS`, `SECURITY_PATH`, and `SECURITY_NETWORK`, and defaults to disabled.
- `config SECURITY_TOMOYO_MAX_ACCEPT_ENTRY` defines the default learning-mode auto-append limit, with range `0..2147483647` and default `2048`.
- `config SECURITY_TOMOYO_MAX_AUDIT_LOG` defines the default in-memory audit log count, same range, default `1024`.
- `config SECURITY_TOMOYO_OMIT_USERSPACE_LOADER` allows activation without invoking a userspace policy loader.
- `config SECURITY_TOMOYO_POLICY_LOADER` sets the default loader path, `/sbin/tomoyo-init`, when the loader is not omitted.
- `config SECURITY_TOMOYO_ACTIVATION_TRIGGER` sets the default trigger path, `/sbin/init`, for invoking the loader.
- `config SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` enables fuzzing-oriented insecure built-in settings and selects loader omission.

## Control Flow

At configuration time, enabling `SECURITY_TOMOYO` makes TOMOYO part of the security build and pulls in securityfs, path hooks, and network hooks. If userspace loading is not omitted, the configured policy loader and activation trigger strings are compiled as defaults and may be overridden by kernel command-line options described in the help text.

The numeric limits become compile-time defaults used by TOMOYO runtime code to bound learning-mode policy growth and in-memory audit-log retention. Enabling insecure built-in settings forces a minimal built-in policy path intended for fuzzing and disables normal runtime policy modification checks according to the help text.

## Dependencies

- Depends on the kernel's generic `SECURITY` infrastructure and `NET`.
- Selects securityfs, path-security hooks, and network-security hooks needed by TOMOYO implementation files.
- The loader options interact with boot-time userspace and command-line parameters `TOMOYO_loader=` and `TOMOYO_trigger=`.
- The insecure fuzzing option depends on TOMOYO and selects `SECURITY_TOMOYO_OMIT_USERSPACE_LOADER`.

## Integration Points

- Drives compilation of the TOMOYO objects listed in the adjacent `Makefile`.
- Supplies `CONFIG_SECURITY_TOMOYO_*` constants consumed by TOMOYO C files for limits, loader behavior, activation trigger, and fuzzing behavior.
- Integrates TOMOYO with securityfs, path, and network LSM hook support by selecting the required framework options.
- Policy loading is integrated with boot sequence paths such as `/sbin/init` or an alternative init specified by kernel command line.

## Risks

- Misconfigured loader or trigger paths can delay or prevent expected policy activation.
- Setting audit log or learning-mode limits too high can increase memory use and policy churn; setting them to zero can suppress expected behavior.
- `SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` is explicitly unsafe outside fuzzing kernels because it weakens policy-loading controls.
- The main option depends on `NET`; builds without networking cannot enable TOMOYO through this Kconfig.

## Test and Build Signals

- Configuration tests should verify that enabling TOMOYO selects `SECURITYFS`, `SECURITY_PATH`, and `SECURITY_NETWORK`.
- Build tests should cover both loader-enabled and loader-omitted configurations.
- Runtime signals include `/sys/kernel/security/tomoyo/` availability, policy loader invocation at the configured trigger, and audit-log capacity matching `SECURITY_TOMOYO_MAX_AUDIT_LOG`.
- Fuzzing builds should explicitly show `SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING=y`; production builds should not.
