# Research: sources/linux/arch/x86/kernel/cpu/common.c

## Purpose
`common.c` is the core x86 CPU initialization pipeline. It owns per-CPU `cpu_info`, boot/secondary CPU identification, feature discovery and forcing/clearing, vendor dispatch, control-register setup, topology-sensitive capability filtering, early command-line CPU policy, per-CPU descriptor/state initialization, and the late handoff into mitigations, FPU, alternatives, and memory-encryption setup.

## Important APIs/Data Structures
- Global CPU state includes per-CPU `cpu_info`, package/thread topology counters (`__max_threads_per_core`, `__num_cores_per_package`, and related exported values), GDT pages, current-task per-CPU variables, and capability override bitmaps `cpu_caps_cleared` / `cpu_caps_set`.
- Vendor dispatch hinges on `struct cpu_dev`, the `cpu_devs[]` registry, `this_cpu`, `init_cpu_devs()`, and vendor helpers loaded from files like `centaur.c` and `cyrix.c`.
- Key identification entry points are `early_cpu_init()`, `early_identify_cpu()`, `identify_cpu()`, `identify_boot_cpu()`, `identify_secondary_cpu()`, `get_cpu_cap()`, `get_cpu_address_sizes()`, and `cpu_set_bug_bits()`.
- Control-register and security helpers include `native_write_cr0()`, `native_write_cr4()`, `cr4_init()`, `setup_cr_pinning()`, `setup_smep()`, `setup_smap()`, `setup_umip()`, `setup_pku()`, and `setup_cet()`.
- Per-CPU runtime init uses `cpu_init_exception_handling()`, `cpu_init_replace_early_idt()`, `cpu_init()`, `syscall_init()`, `setup_getcpu()`, and GDT/TSS helpers.

## Control Flow
- `early_cpu_init()` builds the vendor table and runs `early_identify_cpu(&boot_cpu_data)`. That path performs minimal CPUID/vendor discovery, parses early CPU-related command-line options, initializes topology, sets synthetic always-on features, derives bug bits, configures split-lock policy, and performs BSP-only machine-check setup.
- `identify_boot_cpu()` and `identify_secondary_cpu()` run the full identification path through `identify_cpu()`. That routine resets fields, runs generic identification, parses topology, invokes vendor-specific hooks, initializes bus-lock handling, enables SMEP/SMAP/UMIP/PKU/CET, filters unsupported features, checks CPUID dependencies, initializes PPIN/MCE/NUMA state, and merges common capabilities across CPUs.
- `arch_cpu_finalize_init()` is the late boot funnel. It identifies the boot CPU fully, selects the idle routine, calls `cpu_select_mitigations()`, updates SMT policy, initializes the FPU, copies boot CPU state into per-CPU storage, applies alternatives, finalizes `USER_PTR_MAX`, and initializes memory encryption.
- Per-CPU runtime initialization after bringup is handled by `cpu_init()`, which sets syscall MSRs, resets TLS and debug registers, initializes TLB state, loads TSS/GDT state, and performs architecture-specific setup such as x2APIC or UV handling.
- Feature policy can be forced very early via command-line parsing: `clearcpuid=`, `setcpuid=`, `nopcid`, `noinvpcid`, `nofsgsbase`, `nopku`, `nousershstk`, `fred=off`, and older 32-bit controls like `no387`/`nofxsr`.
- CPU bug enumeration in `cpu_set_bug_bits()` combines architectural capability MSRs, whitelist/blacklist tables, virtualization heuristics, and microcode age checks to set synthetic `X86_BUG_*` flags consumed later by `bugs.c`.

## Dependencies
- Pulls in a large portion of x86 architecture support: alternatives, CPUID API, topology, MTRR/cacheinfo, APIC, exception/FRED setup, MSRs, memory encryption, microcode, NUMA, FPU, TDX/SEV/virtualization, and runtime constants.
- Depends on vendor `cpu_dev` providers from peer files in the same directory for identification and fixups.
- Cooperates directly with `cpuid-deps.c` through `check_cpufeature_deps()` and capability-clearing support.

## Integration Points
- Serves as the coordinator for almost every other file in this subset: vendor init (`centaur.c`, `cyrix.c`), cache initialization (`cacheinfo.c`), split-lock/bus-lock policy (`bus_lock.c`), bug mitigation selection (`bugs.c`), and debug visibility (`debugfs.c` via exported topology counters and `cpu_info`).
- Exports many symbols used by modules, KVM, hotplug, syscall/entry code, and later boot stages.
- Userspace-visible behavior flows through capability reporting, model strings, vulnerability state, syscall enablement, and architecture HWCAP state such as `elf_hwcap2`.

## Risks
- The file is highly order-sensitive. Early and late CPU init paths intentionally run before or after FPU init, alternatives patching, topology setup, or mitigation selection; moving calls can invalidate assumptions.
- Capability bits are a mix of raw CPUID state and synthetic policy. Incorrect forcing/clearing can leave hardware support, software assumptions, and alternatives patching out of sync.
- Secondary CPU identification merges common capabilities into `boot_cpu_data`; mistakes here can under-advertise or over-advertise features system-wide.
- Security-sensitive paths such as CR pinning, CET, PKU, and speculation bug enumeration are centralized here, so regressions can manifest as silent hardening loss rather than obvious crashes.

## Test/Build Signals
- Build signals include many configuration guards (`CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_X86_CET`, `CONFIG_MICROCODE_LATE_LOADING`, `CONFIG_STACKPROTECTOR`, and more) that materially change code paths.
- Boot-time signals include vendor/model printouts, command-line disable messages, CET/UMIP enable logs, microcode-age warnings, and mitigation selection logs triggered later from `bugs.c`.
- Functional signals include correct secondary CPU bringup, accurate common capability masking across CPUs, successful syscall/TSS/IDT initialization, and stable hotplug plus resume behavior.
- Microcode late-load regression checking is explicitly supported through `store_cpu_caps()` and `microcode_check()`, which warn when capability bits change after update.
