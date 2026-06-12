# Research: sources/linux/arch/arm64/include/asm/el2_setup.h

## Purpose
Contains assembly-only macros for initializing EL2 state for KVM and hypervisor operation, including HCR, HCRX, timers, debug controls, and other EL2 system registers.

## Important APIs/Data Structures
- Assembly macros: `init_el2_hcr`, `__init_el2_sctlr`, `__init_el2_hcrx`, `__check_hvhe`, `__init_el2_timers`, `__spe_vers_imp`, `__init_el2_debug`, `__init_el2_lor`, ....
- Important macros/constants: `__ARM_KVM_INIT_H__`.

## Control Flow
The file encodes early boot sequencing in assembler macros. It probes feature registers, decides whether the CPU is effectively VHE-only, programs EL2 control registers accordingly, enables optional features like GCS or LS64 when present, and sets timer/debug ownership before the normal C world starts using EL2.

## Dependencies
- Direct header dependencies: `<asm/kvm_arm.h>`, `<asm/ptrace.h>`, `<asm/sysreg.h>`, `<linux/irqchip/arm-gic-v3.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Consumed by very early hypervisor bring-up code. Its macros rely on system-register definitions, KVM constants, and GIC register layout headers.

## Risks
This header operates before normal recovery paths exist. A wrong system-register write or feature test can leave the host or hypervisor unable to boot safely.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context. The header contains direct-include restrictions, which act as an immediate build-time guard against misuse.
