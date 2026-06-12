# Research: sources/linux/arch/sparc/kernel/sstate.c

## Purpose
This file exposes system “soft state” updates to the Sun4v hypervisor so firmware or service processors can observe Linux lifecycle transitions such as booting, running, panicking, halting, powering off, or rebooting.

## Important APIs/data structures
- `do_set_sstate(unsigned long state, const char *msg)`: central helper that issues `sun4v_mach_set_soft_state()`.
- Notifier callbacks: `sstate_reboot_call()`, `sstate_panic_event()`.
- Init hooks: `sstate_init()` via `core_initcall`, `sstate_running()` via `late_initcall`.
- Static aligned message buffers: `booting_msg`, `running_msg`, `halting_msg`, `poweroff_msg`, `rebooting_msg`, `panicking_msg`.
- State gate: `hv_supports_soft_state`.

## Control flow
- During core init, `sstate_init()` checks `tlb_type == hypervisor`, attempts to register the soft-state HV API group, marks support enabled, notifies PROM guest state, sets “Linux booting”, and registers panic/reboot notifiers.
- On panic, the high-priority panic notifier calls `do_set_sstate(HV_SOFT_STATE_TRANSITION, panicking_msg)`.
- On reboot/halt/poweroff, the reboot notifier selects an appropriate message and sets transition state.
- During late init, `sstate_running()` sets `HV_SOFT_STATE_NORMAL` with the “Linux running” message.

## Dependencies
- Linux notifier and reboot frameworks.
- Sun4v hypervisor APIs: `sun4v_hvapi_register()`, `sun4v_mach_set_soft_state()`.
- SPARC boot/runtime globals such as `tlb_type` and `kimage_addr_to_ra()`.

## Integration points
- Integrates with global panic and reboot notifier chains.
- Depends on hypervisor support and guest PROM cooperation via `prom_sun4v_guest_soft_state()`.
- Uses physical-real-address translation of static message buffers because the hypervisor consumes real addresses.

## Risks
- Only active on hypervisor systems; silent no-op behavior elsewhere is intentional but can hide expectation mismatches.
- Soft-state updates are best-effort: failures only emit warnings and do not block lifecycle actions.
- Message buffers must stay aligned and addressable in a way accepted by the hypervisor API.

## Test/build signals
- Build signals include Sun4v-only header usage and initcall registration.
- Runtime signals are printk warnings on HV failures and observable state transitions in hypervisor/service-processor tooling.
- Panic/reboot test coverage is indirect and hardware-specific.
