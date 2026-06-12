# Research: sources/linux/arch/riscv/kernel/pi/archrandom_early.c

## Purpose
Extracts an early KASLR seed from the RISC-V `zkr` entropy source during pre-relocation boot.

## Important APIs/Data Structures
- `get_kaslr_seed_zkr(const uintptr_t dtb_pa)`.
- Reuses `asm/archrandom.h` by overriding `riscv_has_extension_likely()` and `pr_err_once()` for the early environment.
- Calls `fdt_early_match_extension_isa()` and `csr_seed_long()`.

## Control Flow
The helper first checks the early FDT for a `zkr` ISA extension declaration. If missing, it returns zero. If present, it attempts to read a seed from the CSR-based entropy source; failure again returns zero, and success returns the seed as a `u64`.

## Dependencies
Depends on early `pi` infrastructure, CSR access, early FDT ISA matching, and the generic archrandom helper header adapted for the pre-runtime environment.

## Integration Points
Feeds early boot KASLR randomness decisions before the normal kernel environment is available.

## Risks
- Returning zero is both the “unsupported” and “failed” signal, so callers must treat zero as no seed.
- The early environment intentionally stubs normal extension-probing and logging behavior.

## Test/Build Signals
- The file is compiled into a `__pi_`-prefixed early object by `pi/Makefile`.
