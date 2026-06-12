# Research: sources/linux/arch/s390/kvm/kvm-s390.h

## Purpose
This header is the central s390 KVM interface surface for the `arch/s390/kvm` subtree. It packages inline helpers for common VCPU state manipulation, guest-address decoding, interrupt injection helpers, debug logging macros, and the forward declarations that tie KVM core code to s390-specific implementations such as PV, VSIE, SIGP, GISA, interrupt delivery, and privileged-instruction emulation.

## Important APIs/Data Structures
`union kvm_s390_quad` gives multiple scalar views over the same storage width. The dominant APIs are inline helpers such as `kvm_s390_fpu_store/load()`, CPU-flag setters/tests, prefix getters/setters, operand decoding helpers (`kvm_s390_get_base_disp_*`, `kvm_s390_get_regs_rre()`), facility checks, PSW rewind/forward helpers, and fast PV handle accessors. The file also declares the externally implemented entry points for PV lifecycle, interrupt handling, VSIE, SIGP, GISA/GIB, PER handling, timers, and CPU control.

## Control Flow
Most logic is fast-path inline code executed from intercept handlers. Typical flow is: decode instruction operands from the SIE block, validate guest state, update the SIE block or request bits, and hand off to a subsystem-specific implementation declared later in the file. Macros like `KVM_EVENT`, `VM_EVENT`, and `VCPU_EVENT` feed tracing/debug output without changing control flow.

## Dependencies
The header depends on Linux KVM core types plus s390 architecture facilities such as FPU/vector save-restore, SCLP feature state, DAT/GMAP types, and atomic bit operations on SIE block fields. It also assumes the shapes of `struct kvm`, `struct kvm_vcpu`, `struct kvm_run`, and s390 PSW/SIE structures from broader KVM and asm headers.

## Integration Points
Every listed KVM source file in this work item includes or is referenced by this header. `priv.c`, `sigp.c`, `pv.c`, `pci.c`, and `vsie.c` consume its decoding helpers, request helpers, and declarations. The header also bridges into userspace-visible KVM exits through `struct kvm_run` and into MM/GMAP helpers through `gpa_to_hva()` and related interfaces.

## Risks
Because this file encodes common inline semantics, small mistakes here would propagate widely: incorrect operand decoding, stale CPU-flag manipulation, or wrong PV handle assumptions would break multiple intercept handlers. Prefix handling is especially sensitive because it couples guest address translation, TLB flush requests, and nested virtualization behavior.

## Test/Build Signals
The header has no standalone build target, so validation is indirect: successful compilation of the s390 KVM objects proves type compatibility, while runtime paths are exercised by KVM selftests, guest boot paths, and any trace/debug instrumentation compiled from the declared interfaces.
