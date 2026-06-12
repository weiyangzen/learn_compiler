# Research: sources/linux/arch/arm/include/asm/hypervisor.h

## Purpose
Defines the ARM-facing interface used by the hypervisor subsystem in low-level execution paths.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `kvm_init_hyp_services`, `kvm_arm_hyp_service_available`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_ARM_HYPERVISOR_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `kvm_init_hyp_services`, `kvm_arm_hyp_service_available` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/xen/hypervisor.h`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `kvm_init_hyp_services`, `kvm_arm_hyp_service_available`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ASM_ARM_HYPERVISOR_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
