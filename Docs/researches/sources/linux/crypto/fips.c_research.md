# Research: sources/linux/crypto/fips.c

## Purpose
- Provides the kernel crypto subsystem's global FIPS mode state and notification plumbing.
- It translates boot-time configuration and sysctl exposure into a small shared service other crypto code can consult when deciding whether to panic, reject weak parameters, or emit FIPS failure notifications.

## Important APIs/Data Structures
- Exports the global `int fips_enabled`, the `ATOMIC_NOTIFIER_HEAD(fips_fail_notif_chain)`, and `fips_fail_notify()` for other crypto modules.
- Defines the `/proc/sys/crypto` sysctl table entries `fips_enabled`, `fips_name`, and `fips_version`, with the name/version derived from `CONFIG_CRYPTO_FIPS_*` settings or `UTS_RELEASE`.

## Control Flow
- At boot, `__setup("fips=", fips_enable)` parses `fips=0` or `fips=1`, normalizes the value to boolean form, and logs the resulting mode.
- Module init registers the `crypto` sysctl table, and `fips_fail_notify()` later dispatches the atomic notifier chain only when `fips_enabled` is set.

## Dependencies
- Relies on generic kernel init/sysctl/notifier infrastructure and on generated build metadata from `<generated/utsrelease.h>`.
- Other crypto code depends on this file's exported globals remaining stable because they gate behavior in HMAC, jitterentropy, KDF self-tests, and similar modules.

## Integration Points
- Acts as the cross-module policy point for FIPS-aware code paths; modules include `<linux/fips.h>` and then read `fips_enabled` or call `fips_fail_notify()`.
- The sysctl exposure gives userspace and diagnostics a readonly view of whether the kernel is acting as a FIPS module and which configured name/version strings it advertises.

## Risks
- The file is simple but highly central: if `fips_enabled` is initialized incorrectly, many later crypto decisions will be wrong without local code changes in those consumers.
- Notifier delivery is best-effort infrastructure rather than a hard fail-stop by itself, so consumers must still implement their own permanent-error handling after calling `fips_fail_notify()`.

## Test/Build Signals
- Boot logs showing `fips mode: enabled/disabled` and presence of `/proc/sys/crypto/fips_*` entries are the primary runtime signals.
- There are no unit tests in this file; confidence comes from successful module init and from downstream modules reacting correctly when FIPS mode is enabled.
