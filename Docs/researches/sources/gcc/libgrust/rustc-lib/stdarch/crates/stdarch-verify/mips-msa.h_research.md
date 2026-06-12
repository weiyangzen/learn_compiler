# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-verify/mips-msa.h

## Purpose
This header snapshot is the reference list of GCC MIPS MSA builtin signatures used to verify Rust MSA intrinsic bindings.

## Important APIs/Data Structures
- Hundreds of function declarations of the form `ret_ty __builtin_msa_* (args...)`.
- Encoded immediate pseudo-types such as `imm0_31`, `imm_n16_15`, and `imm0_255`.

## Control Flow
The file itself is static data. `stdarch-verify/tests/mips.rs` parses each non-empty line into an `MsaIntrinsic`, extracts the intrinsic name, argument types, return type, and derives an instruction mnemonic from the builtin identifier.

## Dependencies
- Included verbatim via `include_str!` in the MIPS verification test.

## Integration Points
This header is the external oracle for `core_arch` MIPS MSA bindings. The proc-macro-generated Rust function inventory is checked against declarations from this file.

## Risks
- The snapshot can go stale relative to GCC.
- Its custom pseudo-type vocabulary must stay aligned with the Rust-side parser.

## Test/Build Signals
The file is explicitly documented in the MIPS verification test as coming from GCC documentation, making it a vendor-source build artifact rather than generated local code.
