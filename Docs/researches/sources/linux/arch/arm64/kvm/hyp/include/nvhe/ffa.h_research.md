# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/ffa.h

## Purpose
This header declares the nVHE FF-A initialization and host-call handling interface.

## Important APIs/Data Structures
- Defines `FFA_MIN_FUNC_NUM` and `FFA_MAX_FUNC_NUM`.
- Declares `hyp_ffa_init(void *pages)` and `kvm_host_ffa_handler(struct kvm_cpu_context *host_ctxt, u32 func_id)`.

## Control Flow
- The interface separates one-time FF-A setup from per-call handling of host-originated FF-A function IDs.

## Dependencies
- Includes `asm/kvm_host.h` for `struct kvm_cpu_context`.

## Integration Points
- nVHE host trap/SMC relay code can test whether an SMC falls in the FF-A function range and route it here.

## Risks
- The header itself is small, but the fixed function-ID range is part of the ABI contract with FF-A firmware.

## Test/Build Signals
- Build signal is declaration consistency with the implementation elsewhere in the nVHE tree.
