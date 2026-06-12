# Research: sources/linux/arch/s390/kernel/nospec-sysfs.c

## Purpose
Exposes s390 Spectre mitigation status strings to the generic CPU vulnerability sysfs interface.

## Important APIs/Data Structures
- `cpu_show_spectre_v1()`: always reports user-pointer sanitization as the mitigation.
- `cpu_show_spectre_v2()`: reports one of etokens, execute trampolines, limited branch prediction, or `Vulnerable`.

## Control Flow
- `cpu_show_spectre_v2()` checks mitigation state in priority order: hardware facility 156, then expoline/trampoline usage, then `nobp`, and falls back to `Vulnerable`.
- The functions simply format strings into the caller-provided buffer with `sysfs_emit()`.

## Dependencies
- Depends on facility probing and mitigation helpers from `asm/nospec-branch.h`.
- Uses the generic device attribute ABI.

## Integration Points
- The generic CPU vulnerability sysfs framework calls these helpers when exposing `/sys/devices/system/cpu/vulnerabilities/*`.
- The strings reflect runtime policy controlled by `nospec-branch.c`.

## Risks
- Very small file, but inaccurate ordering or wording would misreport the active mitigation state to userspace tooling.

## Test/Build Signals
- Runtime signal is the contents of the CPU vulnerability sysfs files.
- No local tests exist; correctness is checked indirectly against the chosen mitigation mode.
