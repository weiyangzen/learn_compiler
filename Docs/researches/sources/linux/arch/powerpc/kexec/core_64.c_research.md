# Research: sources/linux/arch/powerpc/kexec/core_64.c

## Purpose
This file contains the 64-bit PowerPC kexec execution path, including image overlap checks, MMU-off segment copying support, CPU shutdown/orchestration, secure-guest handling, and FDT `/cpus` refresh support.

## Important APIs/Data Structures
- `machine_kexec_prepare()` validates that segments do not overlap kernel data or PCI TCE tables.
- `copy_segments()` and `kexec_copy_flush()` implement late copy and icache flush logic.
- CPU orchestration uses `kexec_smp_down()`, `kexec_prepare_cpus_wait()`, `wake_offline_cpus()`, and `kexec_prepare_cpus()`.
- Static handoff structures `kexec_stack` and `kexec_paca` avoid dependence on soon-to-be-overwritten dynamic memory.
- `default_machine_kexec()` switches to the static stack/PACA and calls `kexec_sequence(...)`.
- `update_cpus_node()` rebuilds `/cpus` contents in an FDT from the live OF tree.

## Control Flow
Preparation rejects unsafe destination ranges. At execution time, the code may first stop and synchronize other CPUs, optionally disable relocation on pseries, switch to static stack and PACA state, unshare pages in secure guests, choose whether copying must happen with the MMU off, and then enter the assembly `kexec_sequence` helper. Separate late-init/device-tree helpers publish hash page table properties and update CPU nodes for file-based kexec or crash hotplug flows.

## Dependencies
- SMP, PACA, MMU/firmware/platform hooks, FDT/libfdt, secure virtualization helpers, and generic kexec structures.
- Assembly helper `kexec_sequence` in `misc_64.S`.

## Integration Points
- The main 64-bit arch backend used by `machine_kexec()`.
- Provides `update_cpus_node()` used later by crash hotplug and file-load paths.
- Exports hash-MMU values to `/chosen` for subsequent kernels when applicable.

## Risks
- CPU stop/wait sequencing is highly timing-sensitive and platform-dependent.
- The copy may run with MMU off, so only globals/stack remain safe after a point.
- Secure-guest and relocation-disable hooks add additional platform failure modes.

## Test/Build Signals
- Contains `late_initcall(export_htab_values)` and several runtime orchestration paths.
- Validation requires full kexec reboot testing on SMP, LPAR/non-LPAR, radix/hash, and secure-guest-capable systems.
