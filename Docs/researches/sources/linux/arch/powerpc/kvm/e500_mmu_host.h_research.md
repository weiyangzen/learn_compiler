# Research: sources/linux/arch/powerpc/kvm/e500_mmu_host.h

## Purpose
Declares the minimal public interface of the e500 host-shadow MMU layer for the rest of the e500 KVM code.

## Important APIs/Data Structures
The header exports three functions: `inval_gtlbe_on_host()` for invalidating host shadow state for one guest TLBE, `e500_mmu_host_init()` for per-vCPU host-shadow setup, and `e500_mmu_host_uninit()` for teardown. It intentionally exposes no structures; callers operate on `struct kvmppc_vcpu_e500`.

## Control Flow
`e500_mmu.c` includes this header and calls the invalidation routine whenever guest TLB entries are overwritten or invalidated, and calls init/uninit from vCPU MMU lifecycle setup. The header itself contains no logic beyond include guarding.

## Dependencies
It depends on prior visibility of `struct kvmppc_vcpu_e500`, which comes from surrounding e500 KVM headers, and on the implementation file `e500_mmu_host.c`.

## Integration Points
This header is the boundary between guest-TLB emulation in `e500_mmu.c` and host-shadow management in `e500_mmu_host.c`. Keeping the interface narrow reduces coupling to host-shadow internals such as reverse maps and PFN tracking.

## Risks
The interface is intentionally small, so most risk is semantic rather than syntactic: callers must know when a guest TLBE change requires per-entry invalidation versus a full flush. Because structs are opaque here, mismatches only surface at compile/link time, not through type-rich APIs.

## Test/Build Signals
The main build signal is that `e500_mmu.c` and `e500_mmu_host.c` compile and link together. There are no direct tests for the header itself; validation is indirect through e500 MMU lifecycle and invalidation behavior.
