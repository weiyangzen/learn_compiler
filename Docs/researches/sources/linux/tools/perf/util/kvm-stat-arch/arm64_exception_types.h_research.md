# Research: sources/linux/tools/perf/util/kvm-stat-arch/arm64_exception_types.h

## Purpose
Supplies arm64 KVM exit and ESR exception-class decode tables for perf kvm stat.

## Important APIs/Data Structures
Defines ARM exception constants, `kvm_arm_exception_type`, ESR exception-class constants, helper macro `ECN()`, and `kvm_arm_exception_class` table macro.

## Control Flow
Architecture code expands these macros through `define_exit_reasons_table()` to build lookup tables. General ARM exceptions decode the `ret` field; trap exceptions decode `esr_ec` through the ESR class table.

## Dependencies
Depends only on kernel UAPI-compatible numeric definitions copied into this header and the table shape expected by `kvm-stat.h`.

## Integration Points
Included by `kvm-stat-arm64.c` to map raw tracepoint values into display names.

## Risks
The table can drift from kernel `asm/virt.h`, `asm/kvm_asm.h`, or `asm/esr.h`. Missing new ESR classes produce `UNKNOWN` in reports.

## Test/Build Signals
Build signal is successful macro expansion into `struct exit_reasons_table`. Runtime validation is `perf kvm stat` on arm64 showing named IRQ/SERROR/TRAP/ESR reasons rather than unknown numeric codes.
