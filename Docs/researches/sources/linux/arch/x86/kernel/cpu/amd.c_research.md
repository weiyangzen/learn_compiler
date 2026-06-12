# Research: sources/linux/arch/x86/kernel/cpu/amd.c

## Purpose
This file is the main AMD x86 CPU initialization and quirk handler. It performs early feature discovery, family/model specific MSR workarounds, NUMA/node correction, speculative execution mitigations, memory-encryption gating, Zen generation tagging, cache/TLB detection, KVM-visible debug register mask support, and a few late boot diagnostics such as reset-reason and AGESA reporting.

## Important APIs/Data Structures
- CPU init hooks registered through `static const struct cpu_dev amd_cpu_dev`, including `.c_early_init`, `.c_bsp_init`, `.c_init`, and `.c_detect_tlb`.
- Family/model init functions: `init_amd_k5()`, `init_amd_k6()`, `init_amd_k7()`, `init_amd_k8()`, `init_amd_gh()`, `init_amd_ln()`, `init_amd_bd()`, `init_amd_jg()`, and Zen generation helpers `init_amd_zen{1,2,3,4,5}()`.
- Early policy helpers: `early_init_amd()`, `bsp_init_amd()`, `early_detect_mem_encrypt()`, `bsp_determine_snp()`, `tsa_init()`, `fix_erratum_1386()`, `zen2_zenbleed_check()`.
- NUMA/TLB helpers: `srat_detect_node()`, `nearby_node()`, `cpu_detect_tlb_amd()`.
- Exported debug-register helpers: `amd_set_dr_addr_mask()` and `amd_get_dr_addr_mask()` for breakpoint extension users such as KVM.
- Late diagnostics: `print_s5_reset_status_mmio()` and `print_dmi_agesa()` as `late_initcall`s.

## Control Flow
`early_init_amd()` runs very early to populate baseline AMD capabilities, microcode revision, APIC-ID width, memory-encryption state, and some speculation features before the full CPU init. On the boot CPU, `bsp_init_amd()` adds package-wide policy: TSC validation, VA alignment randomization for family 0x15, LS_CFG-based SSBD setup, resctrl detection, Zen generation tagging, SNP host enablement, TSA mitigation setup, and CPUID-fault enablement.

Later `init_amd()` performs the main per-CPU initialization. It reruns `early_init_amd()`, selects family-specific init functions, applies common Zen setup, applies generation-specific mitigations and feature fixes, detects cache sizes and TLB parameters, corrects NUMA node assignment, initializes cacheinfo, hides unavailable SVM, makes LFENCE serializing when needed, sets ARAT/prefetch/cpu-bug flags, enables IRPERF/TCE as appropriate, and ensures AutoIBRS / APIC MSR fence policy is correct.

The file also exposes maintenance hooks outside initial bring-up. `amd_check_microcode()` reruns the Zenbleed microcode check on all CPUs after microcode changes. `amd_set_dr_addr_mask()` / `amd_get_dr_addr_mask()` manipulate per-CPU debug address-mask MSRs on hardware that supports breakpoint extension. Late initcalls read and clear the FCH S5 reset status MMIO register and scan DMI additional-information entries for AGESA strings.

## Dependencies
- Core x86 CPU feature/MSR infrastructure, cacheinfo, APIC/NUMA topology, resctrl, SEV/SNP, debug registers, DMI, PCI config access, and scheduler/random helpers.
- AMD-specific MSR and FCH register definitions plus platform data from `<linux/platform_data/x86/amd-fch.h>`.
- KVM integration through the exported debug-register mask accessor.

## Integration Points
- Registered into the x86 CPU vendor dispatch with `cpu_dev_register(amd_cpu_dev)`.
- Influences global CPU capabilities and bug flags consumed throughout the kernel.
- Exports `amd_get_dr_addr_mask()` for KVM and uses `amd_set_dr_addr_mask()` internally/externally for breakpoint extension support.
- Coordinates with memory encryption, SEV/SNP, resctrl, cacheinfo, NUMA, and speculation mitigation subsystems.

## Risks
- This file is dense with family/model/stepping- and microcode-specific behavior; regressions often affect only narrow hardware slices and are hard to reproduce.
- Many workarounds write MSRs directly. A wrong condition or wrong MSR bit can alter CPU correctness, security, or virtualization behavior.
- Feature hiding logic such as RDSEED/RDRAND/SVM suppression changes the architectural contract exposed to the rest of the kernel and guests.
- Several mitigations depend on accurate microcode revision matching; stale tables can leave vulnerabilities partially mitigated or unnecessarily disable features.

## Test/Build Signals
- Build signal is successful registration of the AMD CPU vendor implementation and compilation of config-gated subsystems like NUMA, SEV, and DMI.
- Boot logs provide many validation points: warnings about TSC firmware bugs, SVM disabled in BIOS, Zenbleed/Zen1 notices, RDSEED/RDRAND suppression, reset reason, and AGESA string output.
- Runtime validation requires a matrix of AMD families/steppings, virtualization states, and microcode revisions; there are no unit tests embedded here.
