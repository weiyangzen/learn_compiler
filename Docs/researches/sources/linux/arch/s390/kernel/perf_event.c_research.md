# Research: sources/linux/arch/s390/kernel/perf_event.c

## Purpose
This file provides s390 arch glue for perf core outside any specific PMU: instruction-pointer and misc-flag decoding across host/guest contexts, service-level reporting for CPU-measurement facilities, callchain walking, and a shared sysfs formatter for PMU event attributes.

## Important APIs/data structures
- `perf_arch_instruction_pointer()` and `perf_arch_misc_flags()` derive perf-visible execution context from `pt_regs`.
- `sie_block()`, `is_in_guest()`, `instruction_pointer_guest()`, and guest/user-mode helpers inspect KVM SIE state.
- `service_level_perf_register()` registers a `struct service_level`.
- `perf_callchain_kernel()` and `perf_callchain_user()` provide arch callchain collection.
- `cpumf_events_sysfs_show()` formats PMU sysfs event attributes as `event=0x....`.

## Control flow
- Guest detection first checks for user mode, then on KVM builds compares the interrupted PC against `sie_exit` and uses the SIE control block on the interrupted stack.
- `perf_arch_instruction_pointer()` returns either the guest PSW address or the host instruction pointer depending on that guest test.
- `perf_arch_misc_flags()` handles a special case for synthetic `pt_regs` built by `cpum_sf` sampling interrupts, then falls back to guest-aware or plain user/kernel flag classification.
- Service-level registration happens at `arch_initcall`; runtime print functions query `qctri()` and `qsi()` and render current counter/sampling availability into a `seq_file`.
- Callchain helpers delegate to s390 unwinders or user stack walkers.

## Dependencies
- KVM SIE structures when `CONFIG_KVM` is enabled.
- s390 CPU-measurement query helpers from `<asm/cpu_mf.h>`.
- Stack unwinding helpers from `<asm/unwind.h>` and `<asm/stacktrace.h>`.
- Perf core and service-level infrastructure.

## Integration points
- Used by generic perf core whenever it needs arch-specific IP, misc flags, or callchains on s390.
- `cpumf_events_sysfs_show()` is consumed by PMU event catalogs in `perf_cpum_cf_events.c` and `perf_pai.c`.
- The `cpum_sf` PMU relies on the special synthetic-regs handling path in `perf_arch_misc_flags()`.

## Risks
- Guest-context detection relies on stack layout and `sie_exit` heuristics; if either changes, samples could be misattributed to host vs guest.
- The `cpum_sf` synthetic-register special case keys off interrupt code/parameter values and `gprs[15] == 0`; malformed synthetic frames would produce wrong misc flags.
- Service-level data is informational only and may diverge from real PMU usability if authorization changes immediately after query.

## Test/build signals
- Build signal: `arch_initcall(service_level_perf_register)`.
- Runtime validation: `perf_event_print_debug()` output, service-level proc/sys output, and correct host/guest sample attribution when profiling KVM guests.
- Callchain sanity checks should include both kernel and user sampling paths.
