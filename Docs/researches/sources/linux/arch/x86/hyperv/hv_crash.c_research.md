# Research: sources/linux/arch/x86/hyperv/hv_crash.c

## Purpose
This file implements Hyper-V root-partition crash and kdump support, including devirtualization, hypervisor crash coordination, and trampoline setup so Linux can capture hypervisor RAM in vmcore.

## Important APIs/Data Structures
- `struct hv_crash_ctxt` stores the minimal CPU state needed to resume normal kernel execution after the hypervisor returns through the protected-mode trampoline.
- `hv_root_crash_init()` is the main initialization entry point.
- `hv_crash_nmi_local()`, `crash_nmi_callback()`, and `hv_crash_stop_other_cpus()` coordinate crash entry and CPU rendezvous.
- `hv_crash_trampoline_setup()` builds the low-4G code/data page and temporary page tables used by `hv_trampoline.S`.

## Control Flow
- Init registers an NMI handler, queries Hyper-V for the crash dump area, builds the trampoline and page tables, overrides the SMP crash-stop hook, and enables post-notifier crash kexec behavior.
- On a Hyper-V crash, the NMI handler notices a valid crash-dump area marker and enters the shared crash callback path.
- On a Linux crash, the crash-stop hook marks Linux as crashed, NMIs all other CPUs, collects registers where needed, and enters the same callback path.
- The BSP saves context, notifies Hyper-V, fixes up page tables, issues `HVCALL_DISABLE_HYP_EX`, and relies on the assembly trampoline plus `hv_crash_c_entry()` to restore long mode and jump into `__crash_kexec()`.

## Dependencies
- Depends on Hyper-V hypercall pages, NMI infrastructure, APIC IPIs, page-table helpers, and crash/kexec core support.
- Paired tightly with `hv_trampoline.S`, which uses the exact data offsets asserted in this C file.

## Integration Points
- Invoked from `hyperv_init()` for root partitions after the hypercall page is active.
- Replaces `smp_ops.crash_stop_other_cpus` when enabled.
- Exposes `hv_crash_enabled` to the wider kernel.

## Risks
- This is highly stateful low-level crash code; offset mismatches, page-table mistakes, or toolchain instrumentation changes are catastrophic.
- It currently rejects 5-level paging.
- The flow assumes devirtualization can only be done from the BSP and that the hypervisor crash path permits only a very small set of operations.

## Test/Build Signals
- Crash objects are built only with the specialized Makefile flags needed for this path.
- Useful signals are successful initialization logs, working root kdump with Hyper-V present, and correct vmcore capture after both Linux-root and hypervisor crash scenarios.
