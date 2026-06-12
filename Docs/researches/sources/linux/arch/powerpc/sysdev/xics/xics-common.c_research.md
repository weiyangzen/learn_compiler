# Research: sources/linux/arch/powerpc/sysdev/xics/xics-common.c

## Purpose
Provides the shared XICS framework that coordinates presentation-controller (`icp_ops`) and source-controller (`ics`) backends, owns the XICS IRQ domain, and supplies SMP/IPI, CPU setup/teardown, IRQ migration, and common trigger/retrigger policy.

## Important APIs/Data Structures
Key entry points are `xics_init()`, `xics_setup_cpu()`, `xics_teardown_cpu()`, `xics_kexec_teardown_cpu()`, `xics_smp_probe()`, `xics_update_irq_servers()`, `xics_get_irq_server()`, `xics_set_irq_type()`, `xics_retrigger()`, and `xics_register_ics()`. Important shared state includes the global `icp_ops`, `xics_host` IRQ domain, the registered `struct ics *xics_ics`, per-CPU CPPR stacks, and default server identifiers.

## Control Flow
`xics_init()` selects an ICP backend in order of hypervisor, native, then OPAL; assigns `ppc_md.get_irq` to that backend; patches the IPI chip EOI callback; then selects an ICS backend in order of RTAS, OPAL, then native. It next derives server-size information, updates default server values from the boot CPU DT properties, allocates the IRQ domain, and enables CPU participation through `xics_setup_cpu()`. The domain map/xlate callbacks treat IPIs specially, validate hardware IRQs through the active ICS backend, and otherwise bind child IRQs to the active `irq_chip`. SMP helpers request a single IPI mapping, wire `smp_ops->cause_ipi`, and support CPU-offline migration by walking all descriptors and resetting affinities away from the offlining server.

## Dependencies
Depends on generic IRQ domains, SMP/IPI infrastructure, RTAS and firmware feature helpers, the `asm/xics.h` interface, and whichever ICP/ICS backends were compiled in.

## Integration Points
This file is the central orchestrator for the XICS subsystem. All ICP and ICS backends plug into its global state and callback contracts, while the wider PowerPC platform layer uses its init functions and `ppc_md.get_irq` handoff.

## Risks
The subsystem is heavily global and backend-order dependent. If no suitable ICP or ICS backend is available, `xics_init()` leaves partial functionality behind. IRQ migration and server selection also encode policy assumptions such as "all CPUs" or "first online CPU in mask," which may be insufficient for richer topology-aware routing.

## Test/Build Signals
There are no self-tests. Runtime evidence includes backend selection messages, successful XICS IRQ-domain creation, working IPI registration, and stable interrupt routing during CPU hotplug.
