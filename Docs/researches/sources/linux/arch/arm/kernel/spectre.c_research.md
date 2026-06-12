# Research: sources/linux/arch/arm/kernel/spectre.c

## Purpose
This file exposes ARM Spectre mitigation status strings to sysfs and tracks aggregate Spectre v2 mitigation state/methods.

## Important APIs/data structures
- `cpu_show_spectre_v1()`.
- `spectre_v2_update_state(unsigned int state, unsigned int method)`.
- `cpu_show_spectre_v2()`.
- Internal state: `spectre_v2_state`, `spectre_v2_methods`.

## Control flow
The file is mostly status formatting. V1 always reports user-pointer sanitization. V2 status accumulates the strongest observed state and ORs together mitigation methods. Sysfs formatting reports `Not affected`, `Vulnerable`, `Vulnerable: Unprivileged eBPF enabled`, or a mitigation string chosen from the recorded method set.

## Dependencies
- eBPF unprivileged control state from `<linux/bpf.h>`.
- Spectre state/method enums from `<asm/spectre.h>`.

## Integration points
- Called by CPU vulnerability sysfs attribute plumbing.
- Consumes mitigation updates from other ARM Spectre-handling code, including vector-patching logic in `traps.c`.

## Risks
- Status reporting is only as accurate as the update calls from mitigation code.
- Enabling unprivileged eBPF intentionally downgrades reported safety even when architectural mitigations exist.

## Test/build signals
- Runtime signal is sysfs vulnerability output under `/sys/devices/system/cpu/vulnerabilities/`.
- Build is simple; logic depends on `CONFIG_BPF_SYSCALL` for the eBPF warning path.
