# Research: sources/linux/tools/testing/selftests/kvm/arm64/arch_timer_edge_cases.c

## Purpose
`arch_timer_edge_cases.c` is a focused arm64 timer edge-case suite. It validates virtual and physical timer behavior around CVAL/TVAL programming, masking/unmasking, repeated firings, timer reprogramming, counter movement, long delays, userspace counter writes, vCPU migration, and polling/scheduling wait methods.

## Important APIs/data structures
`struct test_vcpu_shared_data` tracks guest interrupt count. `struct test_args` holds iteration count, virtual/physical counter initial values, and an optional vCPU migration flag. `enum sync_cmd` defines guest-to-userspace commands for counter updates, sleeps, and migration. `enum timer_view` selects CVAL or TVAL programming. Large groups of helper functions set timers (`set_cval_irq()`, `set_tval_irq()`, `set_xval_irq()`), wait for IRQs (`wait_for_non_spurious_irq()`, polling variants), run scenario families (`test_basic_functionality()`, `test_reprogram_timers()`, `test_timers_above_tval_max()`, `test_timers_in_the_past()`, `test_long_timer_delays()`), and handle host sync (`handle_sync()`).

## Control flow
`main()` parses arguments, sets counter defaults, creates a single-vCPU VM for the virtual timer and another for the physical timer, runs each, and cleans up. The guest initializes GIC/timer state, calls `guest_run_iteration()` repeatedly according to `test_args.nr_iter`, and runs a comprehensive sequence of timer scenarios. Host `test_run()` handles guest sync commands by setting CNTVCT/CNTPCT through one-reg access, sleeping, scheduling, or migrating the vCPU before resuming execution.

## Dependencies
The file depends on pthread/scheduling APIs, `arch_timer.h`, `gic.h`, and `vgic.h`. Runtime requires arm64 timer registers, VGIC support, KVM timer IRQ routing, and optional multiple pCPUs if migration is requested.

## Integration points
`Makefile.kvm` builds it as `arm64/arch_timer_edge_cases`. It complements the split `arch_timer` test by focusing on single-vCPU edge behavior rather than multi-vCPU periodic IRQ validation.

## Risks
Timer tests are inherently timing-sensitive. Polling, scheduler sleeps, host sleeps, and migration can race with interrupt injection. TVAL boundary tests use `INT32_MAX`/`INT32_MIN`, making sign-extension behavior important. Host counter writes must target the correct timer view and register ID.

## Test/build signals
Pass is completion of both virtual and physical timer runs with no guest assertions. CLI help documents tunables, and failures generally name missed, spurious, late, or unexpected interrupts.
