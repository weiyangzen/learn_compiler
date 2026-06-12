# Research: sources/linux/tools/perf/util/kvm-stat-arch/book3s_hv_exits.h

## Purpose
Provides PowerPC Book3S HV guest-exit vector mappings for perf kvm stat VM-exit reporting.

## Important APIs/Data Structures
Defines `kvm_trace_symbol_exit`, a macro list from interrupt/exit vector codes to names such as system reset, storage faults, decrementer, syscall, trace, and vector facilities.

## Control Flow
PowerPC KVM stat expands this macro into `hv_exit_reasons`; generic exit decoding then maps tracepoint `trap` values to names.

## Dependencies
Depends on Book3S HV vector values and the `exit_reasons_table` initializer format.

## Integration Points
Integrated by `kvm-stat-powerpc.c` when Book3S HV tracepoints are available.

## Risks
Stale mappings or missing vectors produce unknown exit labels. Because this is a macro fragment, syntax errors surface only in including C files.

## Test/Build Signals
Build signal is successful PowerPC KVM stat compilation. Runtime validation is named VM-exit categories in `perf kvm stat` on Book3S HV systems.
