# Research: sources/linux/drivers/cpuidle/coupled.c

## Purpose
This helper implements synchronized entry into coupled idle states on SMP systems where CPUs cannot independently enter deep low-power modes. It coordinates “wait until all are ready, then enter together” semantics for drivers that mark states with `CPUIDLE_FLAG_COUPLED`.

## Important APIs/Data Structures
- `struct cpuidle_coupled` tracks the coupled CPU mask, requested states, combined ready/waiting counters, online count, reference count, and a hotplug prevention flag.
- `cpuidle_coupled_parallel_barrier()` is the reusable per-coupled-state barrier for in-state synchronization.
- `cpuidle_enter_state_coupled()` is the main public control path used by the cpuidle core when a coupled state is selected.
- Registration helpers `cpuidle_coupled_register_device()` and `cpuidle_coupled_unregister_device()` attach/detach devices to a shared coupled-state object.
- Hotplug helpers prevent online-mask changes while CPUs are negotiating coupled idle.

## Control Flow
- A driver marks states as coupled and supplies `coupled_cpus` plus a safe non-coupled fallback state.
- `cpuidle_enter_state_coupled()` first waits in the safe state until all coupled CPUs are idle, using asynchronous “poke” IPIs to wake peers.
- Once every coupled CPU is waiting, the code moves to a ready phase where all CPUs must commit to entering together.
- If any poke arrives or any CPU aborts, the protocol resets and retries; otherwise every CPU enters the deepest state requested by all online members.
- Separate CPU hotplug callbacks temporarily block coupled idle and update the online CPU count.

## Dependencies
- Core cpuidle internals from `cpuidle.h`.
- CPU hotplug state registration.
- SMP call-single infrastructure and low-level synchronization primitives.

## Integration Points
- Shared by coupled-idle platform drivers such as Exynos and some MIPS/Tegra-style implementations selected through `ARCH_NEEDS_CPU_IDLE_COUPLED`.
- Called indirectly by the cpuidle core once a driver exposes coupled states.
- Hotplug integration is installed at `core_initcall()`.

## Risks
- The protocol is synchronization-heavy and sensitive to ordering; most helper comments document races the code is explicitly avoiding.
- Incorrect driver setup of `coupled_cpus`, `safe_state_index`, or state flags can break the protocol or deadlock CPUs.
- The unregister path decrements `refcnt` and frees when non-zero, which is unusual and worth scrutiny during future maintenance.

## Test/Build Signals
- Built only when `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED` is set.
- Runtime signals include successful coupled-state entry under load, safe abort/retry behavior under interrupts, and correct hotplug interaction.
- Failures typically surface as cpuidle registration errors, lockups in deep idle, or hotplug/idle races.
