# Research: sources/linux/arch/arm64/kernel/pointer_auth.c

## Purpose
- Implements arm64 task-level pointer authentication key management and per-key enablement control exposed through prctl/regset plumbing.
- Separates random key reset from selective address-auth enable bits stored in `thread.sctlr_user`.

## Important APIs/Data Structures
- `ptrauth_prctl_reset_keys()`: validates requested key classes, regenerates selected user keys, and installs them.
- `ptrauth_set_enabled_keys()` / `ptrauth_get_enabled_keys()`: map `PR_PAC_*` bitmasks to `SCTLR_EL1` ENIA/ENIB/ENDA/ENDB control bits.
- `arg_to_enxx_mask()`: local helper translating user-visible PAC key masks to hardware enable bits.

## Control Flow
- Each public API first rejects unsupported hardware and compat tasks.
- Reset path either reinitializes all keys or randomizes only the requested subsets, then calls `ptrauth_keys_install_user()`.
- Enablement path updates `tsk->thread.sctlr_user` under `preempt_disable()`, and if the target is current, pushes the new value to hardware with `update_sctlr_el1()`.

## Dependencies
- Depends on cpufeature probes such as `system_supports_address_auth()` and `system_supports_generic_auth()`.
- Uses task/thread state, random byte generation, and pointer-auth helpers from `asm/pointer_auth.h`.

## Integration Points
- Consumed by ptrace/regset code for PAC key exposure and by prctl paths for user control.
- Shares the `update_sctlr_el1()` context-switch machinery implemented in `process.c`.

## Risks
- Incorrect masking could expose unsupported key classes or disable in-kernel assumptions about PAC handling on return to EL0.
- Updating `sctlr_user` must stay synchronized with hardware writes; the preemption comment is security-relevant.

## Test/Build Signals
- Behavior is observable through prctl and ptrace regsets rather than dedicated in-file tests.
- Return codes `-EINVAL` on unsupported hardware, compat tasks, or malformed masks are the primary validation signals.

