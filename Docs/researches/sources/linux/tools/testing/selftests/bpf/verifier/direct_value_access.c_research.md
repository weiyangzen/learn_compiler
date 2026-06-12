# Research: sources/linux/tools/testing/selftests/bpf/verifier/direct_value_access.c

## Purpose
This file validates direct map value access through `BPF_PSEUDO_MAP_VALUE` loads. It tests permitted and rejected offsets, access sizes, boundary conditions, invalid `ld_imm64` encodings, small map value behavior, and read-after-write semantics.

## Important APIs/Data Structures
The file uses `BPF_LD_MAP_VALUE`, `BPF_LD_IMM64_RAW_FULL`, `BPF_ST_MEM`, `BPF_LDX_MEM`, `.fixup_map_array_48b`, `.fixup_map_array_small`, `.errstr`, `.retval`, and alignment flags.

## Control Flow
The write tests load a direct map value pointer at selected offsets, store a byte/half/dword/dword value, and either exit or reload to verify the write. Boundary cases probe offsets near the end of a 48-byte value, negative encoded offsets, very large offsets, and small map values. Invalid instruction cases hand-encode pseudo map value or map FD loads with reserved fields or unsupported immediate combinations.

## Dependencies
The tests depend on map fixup machinery, map value size definitions in the verifier harness, and strict validation of `BPF_LD_IMM64` pseudo-instruction reserved fields.

## Integration Points
This file connects pseudo map-value constants to verifier memory bounds, access-size validation, and instruction decoding. It is important for programs that use direct map value pointers rather than helper-returned pointers.

## Risks
Offset encoding is easy to misread because some negative values appear as large unsigned offsets in diagnostics. Alignment flags can affect whether boundary failures are about range or unaligned access.

## Test/Build Signals
Expected signals include accepted in-bounds writes/reads, rejections with `invalid access to map value pointer`, `value_size=48 off=...`, `R1 min value is outside of the allowed memory range`, `invalid bpf_ld_imm64 insn`, `BPF_LD_IMM64 uses reserved fields`, and `unrecognized bpf_ld_imm64 insn`.
