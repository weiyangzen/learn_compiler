# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-riscv.c

## Purpose
Implements RISC-V-specific KVM stat tracepoint registration and trap-code decoding.

## Important APIs/Data Structures
Builds `riscv_exit_reasons` from `kvm_riscv_trap_class`, exposes `kvm:kvm_entry`/`kvm:kvm_exit`, and registers one `vmexit` event ops. `event_get_key()` reads `scause` and masks the interrupt high bit with `CAUSE_IRQ_FLAG(64)`.

## Control Flow
A timing interval begins on `kvm:kvm_entry` and ends on `kvm:kvm_exit`; the exit sample provides the masked trap cause used by generic decode.

## Dependencies
Depends on evsel field extraction, `kvm-stat.h`, `riscv_trap_types.h`, and a current assumption of 64-bit XLEN.

## Integration Points
Selected by generic `EM_RISCV` dispatch for ISA init, tracepoint list, registered event ops, and skip events.

## Risks
The file has a TODO for 32-bit support; using a hardcoded xlen of 64 would decode interrupt causes incorrectly on RV32. New trap causes require updating the table header. Tracepoint field-name drift in `scause` would break key extraction.

## Test/Build Signals
Build signal is successful RISC-V KVM stat hook compilation. Runtime signal is `exit_reasons_isa = riscv64` and named VM-exit trap classes in reports.
