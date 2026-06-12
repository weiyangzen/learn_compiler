# Research: sources/linux/arch/x86/kernel/cpu/intel.c

## Purpose
This file is the main Intel vendor backend for x86 CPU initialization. It handles early microcode/platform discovery, errata workarounds, feature enable/disable policy, cache/TLB probing, NUMA association, thermal/resctrl setup, and registration of the Intel `cpu_dev`.

## Important APIs/data structures
- `early_init_intel()`, `bsp_init_intel()`, `init_intel()`: staged Intel bring-up hooks.
- `intel_unlock_cpuid_leafs()`: clears BIOS CPUID limiting on supported CPUs.
- Errata helpers: `check_memory_type_self_snoop_errata()`, `probe_xeon_phi_r3mwait()`, `detect_tme_early()`, `intel_workarounds()`.
- TLB/cache helpers: `intel_tlb_lookup()`, `intel_detect_tlb()`, `intel_size_cache()` on 32-bit.
- `zmm_exclusion_list[]`: model match table used to prefer YMM over ZMM on downclock-prone CPUs.
- `struct cpu_dev intel_cpu_dev`: vendor registration with model name tables and callbacks.

## Control flow
Early bring-up reads the microcode revision and platform ID, blacklists broken Spectre-v2 microcode, applies model-specific workarounds such as Atom PSE disabling, cache-alignment fixes, PAT disabling on old family 6 CPUs, and fast-string policy based on `MSR_IA32_MISC_ENABLE`. It also handles constant/nonstop TSC detection, Quark PGE disablement, and TME key-ID based physical-address reduction.

Later initialization performs additional workarounds, initializes cacheinfo, checks architectural perfmon support, sets LFENCE serialization behavior, exposes BTS/PEBS if available, installs CPU bug flags for CLFLUSH/MONITOR errata, derives special legacy model strings on 32-bit, and sets `X86_FEATURE_PREFER_YMM` via `x86_match_cpu(zmm_exclusion_list)`. The tail of `init_intel()` wires in NUMA node detection, FEAT_CTL initialization from `feat_ctl.c`, misc-feature MSR programming for CPUID faulting and Ring 3 MWAIT, split-lock setup, and thermal initialization.

The file also contains 32-bit-only legacy errata handling, including the Pentium Pro RAM bug probe, F00F detection, optional `forcepae`, early APIC errata marking, and usercopy alignment tuning.

## Dependencies
- Broad dependency surface: microcode helpers, topology, NUMA, resctrl, thermal, feature tables, CPU ID matching, MSR helpers, CPUID accessors, and local `cpu.h`.
- Kconfig gates around 32-bit code, topology, and platform subsystems.
- FEAT_CTL and EPB-related behavior is delegated to sibling files.

## Integration points
- Registered as the Intel `cpu_dev`, so generic x86 vendor probing dispatches here.
- Uses `x86_match_cpu()` from `match.c` for model tables and YMM/ZMM policy.
- Calls into `init_ia32_feat_ctl()`, `intel_init_thermal()`, `resctrl_cpu_detect()`, and cacheinfo code shared with other x86 subsystems.
- Capability/bug flags set here influence scheduler, MM, mitigations, user ABI exposure, and SIMD code path selection.

## Risks
- The file encodes many model/stepping-specific errata. Wrong model matching or stale tables can silently expose broken hardware features.
- Early MSR-based policy changes such as CPUID unlimiting, TME phys-bit reduction, and fast-string disabling affect core architectural behavior and can break assumptions in unrelated subsystems.
- Mixing boot-time and per-CPU logic requires care around boot CPU state (`boot_cpu_has`, `boot_cpu_data`) versus local CPU state.

## Test/build signals
- Build signals: large amounts of code are gated by `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_X86_INTEL_USERCOPY`, and related feature configs.
- Runtime signals: `pr_warn`/`pr_info` messages for broken microcode, disabled fast strings, Quark PGE handling, TME BIOS enablement, and BIOS errata; changes should also surface in `/proc/cpuinfo`, CPUID behavior, and perf/thermal/resctrl enablement.
