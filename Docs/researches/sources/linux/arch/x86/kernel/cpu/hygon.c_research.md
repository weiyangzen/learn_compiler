# Research: sources/linux/arch/x86/kernel/cpu/hygon.c

## Purpose
This file registers Hygon CPU vendor support and implements Hygon-specific CPU identification, topology/NUMA handling, capability setup, TLB sizing, security-related MSR tuning, and resource-control detection.

## Important APIs/data structures
- `early_init_hygon()`, `bsp_init_hygon()`, `init_hygon()`: staged vendor hooks used by generic x86 CPU init.
- `srat_detect_node()`: NUMA node fixup logic for Hygon systems.
- `cpu_detect_tlb_hygon()`: fills global TLB descriptor counters from extended CPUID leaves.
- `struct cpu_dev hygon_cpu_dev`: vendor registration record used by generic CPU code.
- Global capability/state helpers: `set_cpu_cap()`, `clear_cpu_cap()`, `set_cpu_bug()`, `msr_set_bit()`, `resctrl_cpu_detect()`.

## Control flow
`early_init_hygon()` seeds baseline architecture flags such as `K8`, constant/nonstop TSC, accumulated power, RAPL, `SYSCALL32`, extended APIC IDs, and `VMMCALL`, and reads the microcode patch level. `bsp_init_hygon()` runs on the boot CPU to validate TSC behavior, select `mwaitx` delay support, attempt LS_CFG-based SSBD mitigation caching, and hand control to resctrl detection.

`init_hygon()` is the full per-CPU bring-up path. It reruns early init, sets general execution behavior flags (`REP_GOOD`, `ZEN`, `CPB`, `ARAT`), populates cache sizes and cacheinfo, fixes NUMA node assignment, checks whether BIOS disabled SVM in `MSR_VM_CR`, turns on serializing `LFENCE` semantics plus `LFENCE_RDTSC`, sets the SYSRET SS attribute bug flag except under Xen PV, validates null-segment clearing, and clears the APIC MSR fencing feature because Hygon does not need it.

`cpu_detect_tlb_hygon()` decodes extended CPUID leaves `0x80000005` and `0x80000006` to populate shared global TLB size variables, with fallback to L1 values when L2 TLB data reports zero.

## Dependencies
- Generic x86 CPU init hooks from local `cpu.h`.
- NUMA/APIC topology helpers and `__apicid_to_node[]`.
- MSR constants such as `MSR_K7_HWCR`, `MSR_AMD64_PATCH_LEVEL`, `MSR_VM_CR`, `MSR_AMD64_DE_CFG`.
- Resctrl/cacheinfo/spec-control infrastructure.

## Integration points
- Registered through `cpu_dev_register(hygon_cpu_dev)` so generic vendor probing can dispatch to Hygon-specific logic.
- NUMA node mapping feeds scheduler and memory placement decisions.
- Security and virtualization feature bits affect speculation mitigations, SVM availability, and timing primitives.
- Cache/TLB sizing informs generic cacheinfo and procfs reporting.

## Risks
- NUMA fallback heuristics mutate CPU-to-node mappings directly and may mask firmware topology bugs while still producing suboptimal placement.
- Clearing or setting feature bits like SVM, SSBD, and APIC fencing changes global behavior with security and performance consequences.
- The commented “spectral chicken” note indicates incomplete or intentionally deferred mitigation logic, which is an area to watch during feature backports.

## Test/build signals
- Build signals: `CONFIG_NUMA`, `CONFIG_X86_64`, `CONFIG_X86_LOCAL_APIC`, and `CONFIG_PCI` alter behavior.
- Runtime signals: warnings for broken TSC frequency behavior or BIOS-disabled SVM, plus visible topology/capability changes in `/proc/cpuinfo`, sysfs cache topology, and virtualization availability.
