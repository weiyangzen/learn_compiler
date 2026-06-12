# Research: sources/linux/arch/s390/include/asm/kvm_host_types.h

## Purpose
Defines the low-level binary layouts for s390 KVM control blocks, especially the SCA/ESCA variants and the SIE block consumed by hardware guest execution.

## Important APIs/data structures
Central types are `union bsca_sigp_ctrl`, `union esca_sigp_ctrl`, `struct bsca_block`, `struct esca_block`, `struct mcck_volatile_info`, and especially `struct kvm_s390_sie_block`. The file also defines many bit encodings such as `CPUSTAT_*`, `ICPT_*`, `ECA_*`, `ECB*`, and `IICTL_CODE_*`.

## Control flow
This file is mostly layout, but the implied control flow is hardware-driven: KVM populates the SIE block fields, enters SIE, and hardware writes back intercept codes, status bits, timer values, guest PSWs, and interrupt state into the same structure for host-side exit handling.

## Dependencies
Depends on atomic types and page helpers, plus architecture control-register constants referenced in initial-mask macros. Address decoding helpers like `sida_addr()` assume standard page translation macros.

## Integration points
Consumed directly by `asm/kvm_host.h`, SIE entry/exit assembly/C code, guest interrupt logic, SIGP/SCA handling, and protected-virtualization code that overlays some fields.

## Risks
This is layout-critical hardware ABI. Field offsets, bit positions, and packing must match IBM architectural expectations exactly. Any accidental change to `struct kvm_s390_sie_block` or the surrounding control blocks would break guest execution immediately or, worse, only on specific intercept paths.

## Test/build signals
Build signals are limited because most errors are semantic rather than syntactic. Real confidence comes from KVM guest execution covering varied intercept codes, timer delivery, SIGP, machine checks, and PV overlays.
