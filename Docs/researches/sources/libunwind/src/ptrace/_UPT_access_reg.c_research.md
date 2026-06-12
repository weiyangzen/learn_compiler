# Research: sources/libunwind/src/ptrace/_UPT_access_reg.c

## Purpose
Implements scalar register access for libunwind-ptrace across several host ptrace APIs and target-specific register conventions.

## Important APIs/Data Structures
Main API is `_UPT_access_reg(...)`. Important data includes `struct UPT_info`, `_UPT_reg_offset[]`, optional `gregset_t`/`iovec` storage, and target-specific special cases such as IA64 NaT/BSP/CFM handling and the RISC-V hard-wired zero register.

## Control Flow
Selects one of several host strategies by feature macro. GETREGSET-style paths fetch a whole register set, index it via `_UPT_reg_offset[]`, mutate one slot, and optionally write the whole set back. Older PEEKUSER/POKEUSER paths perform per-register accesses and contain extra logic for IA64 register-stack state and for RISC-V `x0`, which reads as zero and rejects writes.

## Dependencies
Depends on `_UPT_internal.h`, ptrace host capabilities, `_UPT_reg_offset[]`, and optional IA64 helper headers.

## Integration Points
Forms the scalar half of `_UPT_accessors` and is used by remote unwinding, remote register inspection, and remote resume state staging.

## Risks
High risk surface: wrong offsets, stale host ABI assumptions, or architecture-special-case bugs silently corrupt remote register access.

## Test/Build Signals
Build signal is feature-macro selection of one ptrace strategy. Runtime signal requires per-architecture register round trips, especially on hosts using GETREGSET vs PEEKUSER and on IA64/RISC-V special cases.
