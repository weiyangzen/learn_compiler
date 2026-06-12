# Research: sources/linux/drivers/acpi/riscv/cppc.c

## Purpose
This file implements RISC-V FFH accessors for ACPI CPPC registers. It lets generic ACPI CPPC code read and write firmware-first CPPC registers via either SBI CPPC extension calls or a limited CSR-backed path.

## Important APIs/Data Structures
- `struct sbi_cppc_data` carries a CPPC register number, value, and `sbiret`.
- `sbi_cppc_init()` probes the SBI CPPC extension and caches availability in `cppc_ext_present`.
- `cpc_ffh_supported()`, `cpc_read_ffh()`, and `cpc_write_ffh()` are the architecture hooks expected by the generic CPPC layer.
- Helpers `sbi_cppc_read()/write()` and `cppc_ffh_csr_read()/write()` run on the target CPU via SMP calls.

## Control Flow
- At device-init time, the file checks SBI version and extension support and remembers whether SBI-backed FFH access is usable.
- `cpc_read_ffh()` and `cpc_write_ffh()` reject calls with interrupts disabled, decode the FFH address type, and dispatch work to the target CPU with `smp_call_function_single()`.
- SBI-backed accesses call `sbi_ecall()` using CPPC opcodes; CSR-backed accesses currently support only `CSR_TIME` reads and reject writes.

## Dependencies
- Depends on the generic ACPI CPPC library API contract in `acpi/cppc_acpi.h`.
- Uses RISC-V SBI and CSR access helpers plus cross-CPU function calls.

## Integration Points
- This file is the RISC-V implementation behind generic CPPC FFH reads and writes; the common CPPC code should not need RISC-V-specific logic beyond these hooks.

## Risks
- `cpc_ffh_supported()` always returns true even though actual SBI-backed access may still be unavailable, so callers must tolerate `-EINVAL` from individual accesses.
- CSR support is intentionally narrow; firmware describing unsupported CSR FFH registers will fail at runtime.
- Calls require interrupts enabled because they rely on synchronous cross-CPU dispatch.

## Test/Build Signals
- Runtime coverage should include SBI-present and SBI-absent systems, plus invalid register-type paths.
- `device_initcall()` makes the extension probe part of standard boot sequencing.
