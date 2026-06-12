# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-s390.c

## Purpose
Implements s390 KVM stat support for SIE exits and child intercept events.

## Important APIs/Data Structures
Creates decode tables from s390 SIE UAPI macros for intercept codes, instruction intercepts, SIGP orders, diagnose codes, and program-intercept codes. Registers child event ops for instruction, SIGP, diagnose, and program intercept tracepoints, plus one `vmexit` event ops record.

## Control Flow
Generic SIE enter/exit tracepoints bracket VM-exit timing. Child tracepoints refine the active event key by extracting fields such as `instruction`, `order_code`, or `code`, with instruction values decoded by `icpt_insn_decoder()`.

## Dependencies
Depends on `arch/s390/include/uapi/asm/sie.h`, evsel field extraction, and generic `kvm-stat.h` callbacks.

## Integration Points
Selected by generic `EM_S390` dispatch. ISA init accepts CPU IDs containing `IBM`, installs `SIE` reason tables, and rejects other vendors with `-ENOTSUP`.

## Risks
Vendor-string gating can reject valid environments if cpuid formatting changes. Child event field names are tracepoint ABI dependencies. Skip list hides `Wait state`, which is useful for noise reduction but may surprise users expecting all exits.

## Test/Build Signals
Build signal is access to s390 SIE UAPI definitions. Runtime signals are `exit_reasons_isa = SIE`, available `kvm_s390_*` tracepoints, and decoded child intercept categories in `perf kvm stat`.
