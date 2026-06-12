# Research: sources/linux/tools/perf/util/kvm-stat-arch/book3s_hcalls.h

## Purpose
Provides PowerPC Book3S HV hypercall code-to-name mappings for perf kvm stat hcall reporting.

## Important APIs/Data Structures
Defines the `kvm_trace_symbol_hcall` macro containing H_* hypercall numeric codes and names.

## Control Flow
`kvm-stat-powerpc.c` expands the macro into an exit-reason table and uses it when hcall enter/exit tracepoints bracket a hypercall event.

## Dependencies
Depends on the `define_exit_reasons_table()` table shape from `kvm-stat.h` and PowerPC Book3S HV hypercall ABI values.

## Integration Points
Feeds the PowerPC `hcall` registered event operations so reports can group time/counts by hypercall name.

## Risks
The list is manually maintained and can lag new hypercalls. Unknown codes are reported as `UNKNOWN`, reducing report usefulness but not breaking parsing.

## Test/Build Signals
Build signal is macro expansion in PowerPC KVM stat code. Runtime signal is `perf kvm stat report -e hcall` showing H_* names for Book3S HV tracepoints.
