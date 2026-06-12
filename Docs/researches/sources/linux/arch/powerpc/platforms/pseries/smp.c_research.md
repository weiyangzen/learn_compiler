# Research: sources/linux/arch/powerpc/platforms/pseries/smp.c

## Purpose
This file implements pseries SMP bring-up and IPI behavior. It manages secondary CPU startup via OF hold loops or RTAS `start-cpu`, configures per-CPU interrupt-controller state and VPA registration, and optionally switches sibling IPIs to doorbells when that is faster and supported.

## Important APIs/Data Structures
- `of_spin_mask`: tracks CPUs assumed to be sitting in firmware/OF hold loops.
- CPU startup helpers: `smp_query_cpu_stopped()`, `smp_startup_cpu()`, and `smp_pSeries_kick_cpu()`.
- Interrupt helpers: `dbell_or_ic_cause_ipi()` and `pseries_cause_nmi_ipi()`.
- `pseries_smp_ops`: the pseries implementation of `struct smp_ops_t`.

## Control Flow
`smp_init_pseries()` runs early from platform setup, installs `pseries_smp_ops`, allocates `of_spin_mask`, and seeds that mask based on whether firmware supports `query-cpu-stopped-state`. Later, generic SMP code calls into the pseries ops: `probe` chooses XIVE or XICS and maybe swaps in the doorbell-based IPI helper; `kick_cpu` starts the target CPU if necessary and sets `paca->cpu_start`; `setup_cpu` configures interrupt-controller state and VPA registration. NMI IPIs are sent through `plpar_signal_sys_reset()`.

## Dependencies
It depends on RTAS CPU-start/status services, paca state, XICS/XIVE, VPA registration, doorbell support, secure-guest detection, and KVM guest detection. It also relies on machine descriptor initialization in `setup.c`.

## Integration Points
Its main integration point is the powerpc SMP core through `smp_ops`. It also interacts with CPU hotplug and idle/accounting code indirectly via per-CPU setup and VPA registration.

## Risks
CPU startup behavior varies depending on firmware features, kexec state, SMT topology, and virtualization mode, so subtle environment changes can affect which CPUs are assumed to be spinning already. The doorbell optimization is guarded carefully because it is slower or unusable in some KVM and secure-guest combinations.

## Test/Build Signals
The strongest signal is successful secondary CPU bring-up on boot or hotplug and correct IPI delivery under XICS/XIVE. Runtime diagnostics are mostly startup failure logs and debug traces. There are no local tests; validation is multiprocessor boot and IPI behavior on pseries guests across interrupt-controller and guest-mode variants.
