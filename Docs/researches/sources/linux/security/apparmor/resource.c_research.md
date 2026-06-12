# Research: sources/linux/security/apparmor/resource.c

## Purpose
`resource.c` implements AppArmor mediation for process resource limits. It checks attempts to raise hard rlimits, maps policy rlimit numbers to architecture-specific constants, audits resource decisions, and applies profile rlimits during label transitions.

## Important APIs/Data Structures
- `aa_sfs_entry_rlimit[]` exposes the supported rlimit mask in AppArmor policyfs.
- `aa_map_resource()` maps flattened policy resource numbers through `rlim_map`.
- `aa_task_setrlimit()` is the public mediation entry point for setrlimit operations.
- `__aa_transition_rlimits()` applies old-label soft-limit reset and new-label hard-limit reductions during profile transitions.
- `struct aa_rlimit` data lives in `rules->rlimits.mask` and `rules->rlimits.limits[]`.

## Control Flow
`aa_task_setrlimit()` obtains the target task's newest label. If the target label differs and the subject lacks `CAP_SYS_RESOURCE` under AppArmor, it audits denial against all subject profiles. Otherwise each confined profile runs `profile_setrlimit()`, which denies raising a controlled hard limit above the profile's maximum.

During profile transitions, `__aa_transition_rlimits()` first resets soft limits for resources controlled by the old label, then clamps hard and soft limits for resources controlled by the new label. CPU rlimit changes update POSIX CPU timers when enabled.

## Dependencies
- Kernel rlimit structures, `init_task.signal->rlim`, POSIX timer CPU rlimit updates, and capability constants.
- Generated `rlim_names.h` for audit names and architecture resource mapping.
- AppArmor audit, credential, capability, policy, and label iteration helpers.

## Integration Points
- Called by AppArmor task/resource LSM hooks and domain transition paths.
- Policy unpacking fills `rules->rlimits`.
- Audit output includes the peer label when the target task differs.

## Risks
- Cross-task rlimit changes rely on a capability fallback because AppArmor resource rules assume same-profile operations.
- Resource numbering varies by architecture, so mapping must match the policy compiler's flattened order.
- Transition code mutates current signal rlimits and must keep soft limits no greater than hard limits.
- CPU rlimit handling depends on optional POSIX timer support.

## Test/Build Signals
- Build coverage requires AppArmor resource mediation.
- Runtime audit records include `rlimit=<name>` and `value=<max>`.
- Tests should cover raising controlled and uncontrolled limits, cross-label operations with and without `CAP_SYS_RESOURCE`, architecture mapping, and transition-time clamping.
