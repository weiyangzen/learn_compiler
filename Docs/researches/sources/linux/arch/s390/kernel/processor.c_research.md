# Research: sources/linux/arch/s390/kernel/processor.c

## Purpose
This file handles s390 CPU capability discovery and reporting, CPU MHz tracking, text-patching synchronization, per-CPU initialization, ELF hwcap/platform setup, and `/proc/cpuinfo` iteration.

## Important APIs/data structures
- Global capability outputs: `elf_hwcap` and `elf_platform`.
- `struct cpu_info` per CPU with dynamic/static MHz and `struct cpuid`.
- Init hooks: `cpu_detect_mhz_feature()`, `setup_hwcaps()`, `setup_elf_platform()`.
- CPU/text synchronization helpers: `stop_machine_yield()`, `text_poke_sync()`, `text_poke_sync_lock()`.
- Procfs interface: `show_cpu_summary()`, `show_cpuinfo()`, and `cpuinfo_op`.

## Control flow
- `cpu_detect_mhz_feature()` checks facility 34 and ECAG availability to decide whether MHz tracking is supported.
- `s390_update_cpu_mhz()` adjusts jiffies and, when supported, broadcasts `update_cpu_mhz()` across CPUs to refresh per-CPU dynamic/static MHz.
- `cpu_init()` populates per-CPU CPUID, updates MHz if supported, pins the boot `init_mm` as the active mm, and enters lazy TLB mode for the idle task.
- `setup_hwcaps()` runs at `arch_initcall` and derives the ELF hwcap bitmask from facility bits, machine features, and topology capabilities.
- `setup_elf_platform()` maps machine IDs to strings such as `z14`, `z15`, `z16`, and `z17` for ELF auxiliary-vector exposure.
- `/proc/cpuinfo` uses the `seq_operations` table `cpuinfo_op` to walk online CPUs under `cpus_read_lock()`, printing a summary once and per-CPU topology/ID/MHz data for each online CPU.

## Dependencies
- s390 facility tests, ECAG queries, topology helpers, low-level text-patching support, and SCLP virtualization metadata.
- Procfs `seq_file` infrastructure and CPU hotplug read locking.

## Integration points
- Generic ELF loader/user-space ABI consumes `elf_hwcap` and `elf_platform`.
- Text-patching and stop-machine code rely on `text_poke_sync*()` and `stop_machine_yield()`.
- `/proc/cpuinfo` readers consume `cpuinfo_op`.

## Risks
- Capability reporting is ABI-visible; incorrect hwcap or platform strings can mislead user-space dispatch logic.
- MHz reporting depends on machine support and ECAG semantics; if firmware changes behavior, procfs data may become stale or misleading.
- `stop_machine_yield()` uses preemption heuristics and vCPU preemption checks; tuning mistakes can hurt live patching or stop-machine latency under virtualization.

## Test/build signals
- Build signals: `arch_initcall(setup_hwcaps)` and `arch_initcall(setup_elf_platform)`.
- Runtime validation: `/proc/cpuinfo`, auxv hwcaps/platform, CPU MHz refresh after configuration changes, and successful text patch synchronization during live patching/jump-label use.
