# Research: sources/linux/kernel/bpf/bpf_lsm.c

## Purpose

This file wires BPF programs into Linux Security Module hooks. It declares weak BPF LSM hook targets for the generic LSM hook list, exposes BTF ID sets used for verifier attachment checks, defines helper availability for LSM programs, and classifies hooks for cgroup shims, sleepable programs, trust, sockopt access, and return-value ranges.

## Important APIs/Data Structures

- The `LSM_HOOK` macro expansion creates weak `bpf_lsm_<hook>()` functions that return each hook's default value and can serve as BPF attach targets.
- `bpf_lsm_hooks` is the BTF set of attachable hook functions, while `bpf_lsm_disabled_hooks` rejects problematic hooks.
- `bpf_lsm_verify_prog()` enforces GPL-compatible licensing and validates that `prog->aux->attach_btf_id` points to an enabled BPF LSM hook.
- `bpf_lsm_func_proto()` selects helper prototypes available to BPF LSM programs, including local storage, spin locks, BPRM options, IMA hashes, attach cookies, cgroup helpers, and selected socket option helpers.
- `bpf_lsm_is_sleepable_hook()`, `bpf_lsm_is_trusted()`, and `bpf_lsm_get_retval_range()` expose hook classifications to verifier and program setup code.
- `lsm_verifier_ops` connects LSM programs to `bpf_lsm_func_proto()` and `btf_ctx_access`.

## Control Flow

- At compile time, including `<linux/lsm_hook_defs.h>` twice first emits weak hook functions and then emits BTF IDs for those functions.
- Program verification enters `bpf_lsm_verify_prog()`. The function rejects non-GPL-compatible programs, disabled hook IDs, and attach IDs outside the `bpf_lsm_hooks` set.
- For cgroup LSM programs, `bpf_lsm_find_cgroup_shim()` chooses a run shim. It uses current-task context for hooks with no usable object or in the current-hook set, socket shims when the first BTF argument is `socket` or `sock`, and current-task context otherwise.
- Helper resolution first gives cgroup LSM programs access to common cgroup helpers. It then returns explicit LSM helper prototypes by function ID, with network-only helpers compiled under `CONFIG_NET`.
- Sockopt helpers are only exposed to cgroup LSM programs and only for hook IDs known to run with a locked socket or during safe early unlocked socket initialization.
- Sleepable and untrusted hook queries are simple BTF set membership checks. Return-value range calculation rejects void hooks, allows `0..1` for bool hooks, and allows `-MAX_ERRNO..0` for other available hooks.

## Dependencies

- The file depends on LSM hook definitions, BTF ID set support, BPF verifier types, BPF trampoline context, cgroup BPF infrastructure, local storage helper prototypes, socket storage prototypes, and IMA hash APIs.
- Network-specific classifications and helpers are guarded by `CONFIG_NET` and `CONFIG_SECURITY_NETWORK`.
- Cgroup shim selection is guarded by `CONFIG_CGROUP_BPF`.
- Hook availability is driven by BTF IDs, so the names and prototypes of generated `bpf_lsm_*` functions are part of the verifier contract.

## Integration Points

- BPF program loading uses `bpf_lsm_verify_prog()` and `lsm_verifier_ops` to decide whether a program may attach to a requested LSM hook.
- Runtime cgroup LSM dispatch uses `bpf_lsm_find_cgroup_shim()` to route hooks through current, socket, or sock execution helpers.
- The helper prototype table integrates BPF LSM with inode storage, socket storage, cgroup helpers, spin locks, BPRM secureexec control, IMA hashing, attach cookies, and tracing fallback helpers.
- `sleepable_lsm_hooks` controls whether sleepable BPF LSM programs may attach and whether sleep-only helpers such as IMA hash helpers are allowed.
- `untrusted_lsm_hooks` informs code that needs to know whether hook arguments can be treated as trusted kernel objects.

## Risks

- Hook classification is security-sensitive. Adding a hook to the wrong BTF set can expose helpers in an unsafe context, allow sleeping where page faults are disabled, or treat untrusted objects as trusted.
- Disabled hooks are explicitly blocked because their signatures or semantics are not suitable for BPF attachment. Accidentally removing a disabled entry can create verifier or runtime hazards.
- Sockopt helper exposure depends on lock-state assumptions encoded in BTF sets. Misclassification can violate socket locking rules.
- The return-value range policy simplifies most hooks to negative errno or zero. Hooks with unusual return conventions need explicit handling such as `bool_lsm_hooks`.
- Weak generated hook functions rely on names matching `lsm_hook_defs.h`; signature drift affects BTF attach IDs and verifier access.

## Test/Build Signals

- Build signal: compilation exercises macro expansion over all LSM hook definitions and conditional BTF IDs for network, audit, key, and path-security configurations.
- Verifier signal: loading BPF LSM programs should reject non-GPL licenses, disabled hooks, and non-LSM BTF attach IDs with clear verifier log messages.
- Helper signal: cgroup LSM programs should see cgroup helpers and appropriate sockopt helpers only on classified hooks.
- Sleepable signal: sleepable program attachment and IMA hash helper availability should match `sleepable_lsm_hooks`.
- Return-range signal: verifier tests should confirm bool hooks only allow `0` or `1`, while ordinary non-void hooks allow negative errno through zero.
