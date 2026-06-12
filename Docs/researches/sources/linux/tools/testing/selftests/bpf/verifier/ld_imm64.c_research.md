# Research: sources/linux/tools/testing/selftests/bpf/verifier/ld_imm64.c

## Purpose
This file validates `BPF_LD_IMM64` instruction-pair rules. It checks that jumps cannot land in the middle of a 64-bit load, second-half encodings are constrained, map pseudo loads require valid fixups, and reserved fields are rejected.

## Important APIs/Data Structures
The tests use `BPF_LD_IMM64`, `BPF_RAW_INSN(BPF_LD | BPF_IMM | BPF_DW, ...)`, `BPF_LD_IMM64_RAW_FULL`, `.fixup_map_hash_48b`, `.errstr`, `.errstr_unpriv`, and `.retval`.

## Control Flow
Early tests branch over or into sequences containing 64-bit immediate pairs and expect middle-of-instruction jumps to reject. Middle tests hand-encode valid and invalid pairs, checking reserved source/destination/off/imm fields. Later tests probe pseudo map FD/value load validity, including invalid pointers and nonzero second-immediate fields.

## Dependencies
The file depends on the verifier instruction decoder's special two-slot handling for `ldimm64` and on map fixup infrastructure for pseudo map references.

## Integration Points
This is central decoder validation for all verifier tests that use 64-bit immediates or pseudo map loads.

## Risks
Instruction indexing around two-slot loads is fragile. Error strings also depend on whether the decoder reports a generic invalid pair, reserved fields, invalid map pointer, or unrecognized pseudo form first.

## Test/Build Signals
Expected signals include rejections for `jump into the middle of ldimm64 insn 1`, `invalid bpf_ld_imm64 insn`, `uses reserved fields`, `not pointing to valid bpf_map`, and `unrecognized bpf_ld_imm64 insn`, plus accepted raw immediate loads returning `0` or `1`.
