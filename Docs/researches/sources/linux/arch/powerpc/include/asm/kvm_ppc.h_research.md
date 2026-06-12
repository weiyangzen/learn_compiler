# Research: sources/linux/arch/powerpc/include/asm/kvm_ppc.h

## Purpose
Provides the top-level common API for PowerPC KVM core code. It declares the main vCPU run/emulation/MMU entry points, the architecture operation table, many helper macros for one-reg access and field extraction, and a large number of interrupt-controller and real-mode hooks.

## Important APIs/Data Structures
Key interfaces include `kvmppc_vcpu_run()`, `kvmppc_emulate_instruction()`, `kvmppc_emulate_loadstore()`, `kvmppc_ld()/st()`, `kvmppc_xlate()`, VM/memslot lifecycle hooks, HPT and RTAS operations, `struct kvmppc_ops`, `union kvmppc_one_reg`, `kvmppc_get_last_inst()`, `kvmppc_get_field()`, `kvmppc_set_field()`, and many XICS/XIVE/MPIC helper declarations.

## Control Flow
The implied control flow is the core KVM loop: userspace or kernel enters `kvmppc_vcpu_run()`, traps route into instruction fetch and emulation helpers, load/store helpers translate guest addresses, and backend-specific `kvmppc_ops` callbacks handle VM/vCPU lifecycle, MMU setup, irqchip integration, nested support, and secure guest enablement. The header also includes many config-dependent fast paths and stub fallbacks.

## Dependencies
Dependencies span generic KVM types, Book3S or BookE specializations, `asm/inst.h`, PACA/XIVE support for some builds, and numerous config flags that materially alter the available helpers.

## Integration Points
This file is the common seam between generic KVM core code and the PowerPC backend. It also links multiple subdomains together: instruction emulation, memory management, hypercall handling, interrupt controllers, one-reg ioctl handling, and real-mode assist paths.

## Risks
Risk is high because of scope and conditional complexity. Stubbed-out controller hooks can mask missing functionality, and helper macros like `one_reg_size`, `get_reg_val`, and `set_reg_val` are user-ABI sensitive. The interrupt-controller section also mixes multiple hardware generations under one interface.

## Test/Build Signals
Build signals should include PR/HV, BookE/Book3S, MPIC/XICS/XIVE, and nested/secure-guest permutations. Runtime coverage should validate vCPU run loops, instruction emulation, one-reg ioctls, hypercalls, irqchip wiring, and real-mode fast-kick behavior.
