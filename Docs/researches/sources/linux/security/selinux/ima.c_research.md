# Research: sources/linux/security/selinux/ima.c

## Purpose
`ima.c` measures SELinux critical state into the IMA subsystem. It records SELinux initialization/enforcing/checkreqprot state, all policy capability states, and, after initialization, a hash measurement of the loaded SELinux policy.

## Important APIs/Data Structures
The exported APIs are `selinux_ima_measure_state()` and `selinux_ima_measure_state_locked()`. The main helper is `selinux_ima_collect_state()`, which builds a semicolon-delimited state string from `selinux_initialized()`, `enforcing_enabled()`, `checkreqprot_get()`, `selinux_state.policycap[]`, and `selinux_policycap_names[]`.

## Control Flow
`selinux_ima_measure_state()` asserts the policy mutex is not held, locks `selinux_state.policy_mutex`, calls the locked variant, and unlocks. `selinux_ima_measure_state_locked()` asserts the mutex is held, collects state text, measures it as `"selinux-state"`, and exits early if SELinux is not initialized. Once initialized, it calls `security_read_state_kernel()` to obtain the binary policy, measures it as `"selinux-policy-hash"` with hashing requested, and frees the vmalloc policy buffer.

## Dependencies
The file depends on `linux/ima.h`, `linux/vmalloc.h`, and SELinux state/policy helpers from `security.h`. Local `ima.h` supplies the public declaration or no-op stubs based on `CONFIG_IMA`.

## Integration Points
SELinux policy load and state-change paths can call these APIs to feed IMA measurements. The measurement keys `"selinux"`, `"selinux-state"`, and `"selinux-policy-hash"` are part of the cross-subsystem contract with IMA policy and attestation consumers.

## Risks
The state string length depends on `__POLICYDB_CAP_MAX` and `selinux_policycap_names[]`; mismatches would corrupt measurement content or truncate. Locking is strict: callers that already hold `policy_mutex` must use the locked variant. Policy measurement only happens after initialization, so pre-policy boots intentionally measure state but not policy.

## Test/Build Signals
Build coverage requires `CONFIG_IMA`; without it, `include/ima.h` provides no-op stubs. Runtime signals include IMA measurement list entries for SELinux state and policy hash, warnings from failed string operations, successful `security_read_state_kernel()` calls, and lockdep cleanliness around `policy_mutex`.
