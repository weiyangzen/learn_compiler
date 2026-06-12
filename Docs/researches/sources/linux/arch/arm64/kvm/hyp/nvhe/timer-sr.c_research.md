# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/timer-sr.c

## Purpose
This file handles the small but critical timer state transitions needed around nVHE guest entry and exit, especially the decision to trap or expose physical/virtual timer and counter access.

## Important APIs/data structures
- `__kvm_timer_set_cntvoff()` writes `CNTVOFF_EL2`.
- `__timer_disable_traps()` configures `CNTHCTL_EL2` so the host regains direct physical timer/counter access.
- `__timer_enable_traps()` configures `CNTHCTL_EL2` for guest execution, taking protected mode, host physical offset policy, hVHE layout, and broken-`cntvoff` quirks into account.

## Control flow
- Guest entry calls `__timer_enable_traps()` after stage-2 and trap activation so guest-visible timer access matches its VM policy.
- Guest exit calls `__timer_disable_traps()` before returning to the host so host EL1 regains the expected timer view.
- `CNTVOFF_EL2` is updated independently when host hypercalls request a new virtual offset.

## Dependencies
- Uses arch timer definitions, KVM VM timer policy from `struct kvm`, and capability helpers such as `has_hvhe()` and `has_broken_cntvoff()`.
- Called from `switch.c` and indirectly from hypercall handling in `hyp-main.c`.

## Integration points
- This file is the timer-specific part of the broader host/guest world-switch sequence.
- Protected mode behavior is integrated with `is_protected_kvm_enabled()`, which changes whether the physical counter is offset-trapped.

## Risks
- The `has_hvhe()` shift logic changes the bit positions written into `CNTHCTL_EL2`; a wrong shift would expose or trap the wrong resources.
- Broken `cntvoff` hardware is handled by trapping virtual timer/counter accesses, so a missed quirk would give guests incorrect time.

## Test/build signals
- Comments explicitly document that VHE uses a different timer setup path, making this file’s scope a configuration-sensitive runtime signal.
- The code’s simple register programming makes integration testing through guest timer behavior the main validation path.
