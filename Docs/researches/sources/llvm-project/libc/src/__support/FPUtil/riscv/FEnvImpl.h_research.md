# Research: sources/llvm-project/libc/src/__support/FPUtil/riscv/FEnvImpl.h

## Purpose
Implements RISC-V floating point environment operations for libc fenv support using `frm`, `fflags`, and `fcsr` CSR instructions.

## Important APIs/Data Structures
`struct FEnv` defines RISC-V rounding-mode and exception-bit constants plus CSR get/set helpers. Free functions implement `clear_except`, `test_except`, `set_except`, `raise_except`, `get_round`, `set_round`, `get_env`, and `set_env`; exception enable APIs are stubbed because RISC-V lacks enable bits.

## Control Flow
Exception functions translate fenv macros to CSR bits, read/modify/write `fflags`, and translate status back to macros. Rounding functions map between FE_* modes and `frm` values, rejecting unsupported modes. Environment save/restore copies the low fcsr byte while preserving reserved bits for non-default environments.

## Dependencies
It depends on fenv/stdint/fenv_t headers, `FPBits` indirectly, inline assembly attributes, and config macros.

## Integration Points
This header is selected as `FPUtil/FEnvImpl.h` for RISC-V targets and is consumed by math helpers that raise exceptions or query rounding.

## Risks
RMM and DYN rounding modes are intentionally ignored and map to error. Exception enable/disable behavior is limited compared with x86 because the ISA has no trap-enable CSR bits here. `fenv_t` is treated as a `uint32_t` storage object.

## Test/Build Signals
RISC-V builds should validate inline assembly constraints. Tests should exercise CSR round-trip of rounding modes, individual exception flags, default environment reset, reserved-bit preservation, and expected `enable_except` failure behavior.
