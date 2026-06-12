# Research: sources/linux/kernel/printk/sysctl.c

## Purpose

`sysctl.c` registers printk-related `/proc/sys/kernel` controls for log levels, ratelimiting, artificial printk delay, `/dev/kmsg` behavior, and restricted access policies.

## Important APIs and Data Structures

- `printk_sysctls[]` is the static control table.
- `proc_dointvec_minmax_sysadmin()` wraps `proc_dointvec_minmax()` and requires `CAP_SYS_ADMIN` for writes.
- Sysctl entries include `printk`, `printk_ratelimit`, `printk_ratelimit_burst`, `printk_delay`, `printk_devkmsg`, `dmesg_restrict`, and `kptr_restrict`.
- `printk_sysctl_init()` registers the table under `"kernel"`.

## Control Flow

At init, `printk_sysctl_init()` calls `register_sysctl_init("kernel", printk_sysctls)`. Each sysctl points to an existing printk/global variable and a handler. Simple integer arrays use `proc_dointvec`, jiffy-valued ratelimit interval uses `proc_dointvec_jiffies`, bounded values use min/max handlers, and privileged restriction knobs use the admin-checking wrapper.

## Dependencies

The file depends on printk globals, capability checks, ratelimit state, sysctl handlers, and internal printk helpers such as `devkmsg_sysctl_set_loglvl()`.

## Integration Points

The registered controls appear under `/proc/sys/kernel` when sysctl support is enabled. They affect console verbosity, printk throttling, delayed printk behavior, `/dev/kmsg` logging policy, dmesg access, and `%pK`/kernel pointer disclosure policy.

## Risks

Permission handling is security-sensitive for `dmesg_restrict` and `kptr_restrict`; allowing unprivileged writes would weaken system hardening. `printk_delay` is bounded at 10000 ms to avoid unbounded delay injection. The `printk` entry exposes four integers, so callers must preserve the expected layout of console loglevel variables.

## Test and Build Signals

Build depends on sysctl/printk configuration and the referenced globals. Runtime signals include visible `/proc/sys/kernel/printk*`, `/proc/sys/kernel/printk_devkmsg`, `/proc/sys/kernel/dmesg_restrict`, and `/proc/sys/kernel/kptr_restrict` entries; writes outside min/max ranges should fail or clamp per handler behavior, and unprivileged writes to restricted knobs should return `-EPERM`.
