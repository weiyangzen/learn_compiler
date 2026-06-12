# Research: sources/linux/kernel/ksyms_common.c

## Purpose
`ksyms_common.c` contains generic kallsyms visibility policy that is independent of the main `CONFIG_KALLSYMS` implementation. Its main job is deciding whether kernel symbol addresses may be shown to a given credential.

## Important APIs and Data Structures
- Public API: `kallsyms_show_value(const struct cred *cred)`.
- Internal helper: `kallsyms_for_perf()` checks perf policy when `CONFIG_PERF_EVENTS` is enabled.
- Uses global policy inputs `kptr_restrict` and, conditionally, `sysctl_perf_event_paranoid`.

## Control Flow
`kallsyms_show_value()` switches on `kptr_restrict`. With `kptr_restrict == 0`, non-privileged visibility is allowed only when perf policy is permissive; otherwise it falls through to capability checks. With `kptr_restrict == 1`, callers need `CAP_SYSLOG` in `init_user_ns` without audit. Other cases return false.

## Dependencies
The file depends on kallsyms declarations, security capability checks, init user namespace state, and optional perf-event sysctl state.

## Integration Points
- Used by kallsyms, kprobes debugfs, and other kernel symbol-reporting paths to mask addresses.
- Aligns symbol disclosure with global kernel pointer restriction and perf-event paranoia settings.

## Risks
- This is a kernel address disclosure policy boundary; relaxing it can weaken KASLR and related hardening.
- Capability checks are against `init_user_ns`, which is intentional for global kernel address visibility but relevant to container behavior.
- Perf policy interaction means visibility can change when `sysctl_perf_event_paranoid` changes.

## Test/Build Signals
- Build with and without `CONFIG_PERF_EVENTS`.
- Runtime tests should vary `kptr_restrict`, `perf_event_paranoid`, and `CAP_SYSLOG` credentials and confirm kallsyms/debugfs address visibility follows policy.
