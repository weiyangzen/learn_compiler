# Research: sources/linux/tools/perf/util/kvm-stat-arch/riscv_trap_types.h

## Purpose
Defines RISC-V interrupt and exception cause constants for KVM stat trap decoding.

## Important APIs/Data Structures
Provides `CAUSE_IRQ_FLAG(xlen)`, interrupt cause constants, exception cause constants, helper `TRAP(x)`, and `kvm_riscv_trap_class` table macro.

## Control Flow
RISC-V KVM stat masks the high interrupt bit from `scause`, then decodes the remaining cause through a table generated from this macro list.

## Dependencies
Depends on Linux `_AC` constant macro availability through including headers and on RISC-V privileged architecture cause values.

## Integration Points
Included by `kvm-stat-riscv.c` to create the exit reason table for `perf kvm stat`.

## Risks
New or vendor-specific trap causes require table updates. The interrupt flag macro is xlen-sensitive, so callers must pass the correct XLEN.

## Test/Build Signals
Build signal is successful macro expansion into an exit table. Runtime validation is named RISC-V trap causes rather than raw `scause` numbers.
