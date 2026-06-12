# Research: sources/linux/arch/x86/kernel/paravirt.c

## Purpose
This file defines the default x86 paravirtualization contract on bare hardware. It provides the native `pv_info` description and fills `pv_ops` with native instructions or no-op callbacks that hypervisor code can later patch.

## Important APIs/Data Structures
The central objects are `struct pv_info pv_info` and `struct paravirt_patch_template pv_ops`, both exported. Small assembly helpers such as `paravirt_ret0`, `_paravirt_ident_64`, `pv_native_save_fl`, and IRQ/CR helpers provide patchable low-level implementations.

## Control Flow
There is almost no dynamic control flow here; the file is mostly static initialization. `default_banner()` prints the current paravirt platform name, and the various `pv_native_*` helpers wrap native instructions in noinstr-safe functions. `pv_ops` is initialized so CPU, IRQ, MMU, and lazy-mode call sites can run correctly even before any hypervisor-specific overrides happen.

## Dependencies
It depends on the paravirt patching ABI, low-level x86 native instruction helpers, and many architecture subsystems including TLS, paging, TLB flush, debug registers, APIC, timers, and fixmap.

## Integration Points
Any code using `pv_ops` or `pv_info` ultimately reaches this file unless a hypervisor replaces entries. The exported symbols are foundational for Xen/KVM paravirt glue and for patch-time alternatives emitted by arch code.

## Risks
Because this is the default patch template, omissions or wrong calling conventions have broad blast radius. The file also has many `CONFIG_PARAVIRT_XXL` gates, so behavior differs materially across build configurations.

## Test/Build Signals
Successful boot on bare metal is the basic signal. Hypervisor backends implicitly rely on the structure layout and native defaults matching the paravirt ABI.
