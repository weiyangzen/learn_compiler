# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-loongarch.c

## Purpose
Implements LoongArch-specific KVM stat tracepoint registration and exit reason decoding, including privileged-instruction subclassification.

## Important APIs/Data Structures
Defines LoongArch exception constants and `loongarch_exit_reasons`, tracepoint list including `kvm:kvm_enter`, `kvm:kvm_reenter`, `kvm:kvm_exit`, and `kvm:kvm_exit_gspr`, a child event for GSPR exits, and one `vmexit` event ops record.

## Control Flow
Generic exit begin handles `kvm:kvm_exit`; end is either `kvm:kvm_enter` or `kvm:kvm_reenter`, reflecting immediate guest reentry. Child `kvm_exit_gspr` samples inspect `inst_word` to classify CPUCFG, CSR, IOCSR, idle, or other privileged traps.

## Dependencies
Depends on `kvm-stat.h`, evsel field extraction, parse-events/pmus includes, and LoongArch tracepoint field names.

## Integration Points
Selected through generic `EM_LOONGARCH` dispatch for tracepoints, registered event ops, skip events, and ISA initialization.

## Risks
Instruction decoding is intentionally narrow and can misclassify new privileged instruction encodings. Tracepoint adjacency assumptions are part of the timing model. Field-name or tracepoint-name drift breaks reports.

## Test/Build Signals
Build signal is LoongArch KVM stat objects resolving the arch hooks. Runtime signal is `exit_reasons_isa = loongarch64` and VM-exit reports that separate GSPR subclasses such as CPUCFG/CSR/IOCSR/Idle.
