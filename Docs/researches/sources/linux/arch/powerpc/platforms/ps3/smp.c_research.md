# Research: sources/linux/arch/powerpc/platforms/ps3/smp.c

## Purpose
This file provides PS3-specific SMP message delivery. It sets up per-CPU virtual interrupts used as IPIs and installs the platform's `smp_ops` implementation.

## Important APIs/data structures
The main state is `DEFINE_PER_CPU(unsigned int [MSG_COUNT], ps3_ipi_virqs)`, where `MSG_COUNT` is four and is expected to align with the PowerPC message IPI constants. `ps3_smp_probe()` allocates receive ports and requests IPIs. `ps3_smp_message_pass()` sends an event to a target CPU. `ps3_smp_cleanup_cpu()` tears ports down, and `smp_init_ps3()` publishes `ps3_smp_ops`.

## Control flow
During PS3 machine setup, `smp_init_ps3()` points the global `smp_ops` at this file's implementation. When the SMP core probes CPUs, `ps3_smp_probe()` iterates CPUs 0 and 1, creates LV1 event receive ports for each message class, converts them into Linux IPIs with `smp_request_message_ipi()`, and registers debug-break support on the NMI IPI. Runtime messaging uses `ps3_smp_message_pass()` to look up the already-created virq and inject a local event on the remote CPU. CPU teardown destroys the receive ports without calling `free_irq()` from interrupt context.

## Dependencies
The code depends on generic SMP infrastructure plus PS3 platform event helpers from `platform.h`, including `ps3_event_receive_port_setup()`, `ps3_send_event_locally()`, `ps3_register_ipi_irq()`, and `ps3_register_ipi_debug_brk()`.

## Integration points
`setup.c` calls `smp_init_ps3()` during machine setup. `ps3_kexec_cpu_down()` in `setup.c` also calls `ps3_smp_cleanup_cpu()` to release per-CPU interrupt resources during kexec shutdown.

## Risks
The implementation assumes exactly two CPUs by hard-coding `for (cpu = 0; cpu < 2; cpu++)`, so it is tightly bound to PS3 hardware expectations. Failed IPI setup silently leaves some `virqs[i]` as zero, which means partial functionality is possible. The compile-time `BUILD_BUG_ON()` checks protect message ordering but make the code brittle if generic PPC message numbering changes.

## Test/build signals
The file is only active when PS3 builds with `CONFIG_SMP`. Successful runtime behavior shows up as working reschedule, call-function, tick-broadcast, and NMI IPIs on PS3. Failures would appear as debug logs around event receive port setup or broken inter-CPU messaging during boot and shutdown.
