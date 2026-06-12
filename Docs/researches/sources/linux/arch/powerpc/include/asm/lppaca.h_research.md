# Research: sources/linux/arch/powerpc/include/asm/lppaca.h

## Purpose
Defines the PAPR logical partition per-processor area (`lppaca`) and SLB shadow structures shared between the hypervisor and a PowerPC Book3S guest or host. It documents the hypervisor contract and provides convenience accessors over PACA-linked instances.

## Important APIs/Data Structures
The main data structures are `struct lppaca` and `struct slb_shadow`. Important helpers/macros are `lppaca_of(cpu)`, `LPPACA_OLD_SHARED_PROC`, `lppaca_shared_proc()`, and `get_lppaca()` on pSeries builds.

## Control Flow
There is little executable flow here. The runtime model is that the kernel or KVM registers an `lppaca` with the hypervisor, updates selected fields as CPU state changes, and optionally queries `lppaca_shared_proc()` to infer shared-processor mode.

## Dependencies
Dependencies include cacheline alignment, thread count constants, MMU definitions, firmware feature probing, and PACA accessors. The file is kernel-only and Book3S-specific.

## Integration Points
Integration points include hypervisor VPA registration (`H_REGISTER_VPA` and related calls), scheduler/idle state tracking, dispatch trace logging, KVM guest counter enablement, and SLB shadow save/restore behavior.

## Risks
Risk centers on structure layout fidelity. The comments explicitly describe size, alignment, and boundary constraints, and KVM/hypervisor compatibility depends on honoring them. The use of a non-architected status bit (`LPPACA_OLD_SHARED_PROC`) is another long-term fragility.

## Test/Build Signals
Build signals are compile coverage for Book3S and pSeries configurations. Runtime validation should include VPA registration acceptance, shared-processor detection, and correct hypervisor interactions on pSeries/KVM hosts.
