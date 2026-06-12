# Research: sources/linux/tools/arch/x86/include/asm/inat_types.h

## Purpose
`inat_types.h` supplies the scalar types shared by the instruction attribute table and instruction decoder.

## Important APIs/Data Structures
- `insn_attr_t` is an unsigned integer holding the packed attribute bit field defined in `inat.h`.
- `insn_byte_t` is an unsigned byte used for instruction-stream bytes.
- `insn_value_t` is a signed integer used for decoded field values.

## Control Flow
There is no control flow. The header establishes type widths and signedness used by the decoder and table lookup helpers.

## Dependencies
- It has only include guards and no external includes.
- It is included by `inat.h`, which in turn is included by `insn.h` and the decoder implementation.

## Integration Points
- `struct insn_field` in `insn.h` stores `insn_value_t` plus byte views.
- `inat.c` returns `insn_attr_t` values from generated tables.
- Consumers rely on these typedefs to keep table storage and decoder field storage consistent.

## Risks
- Changing `insn_attr_t` width can invalidate generated table storage or bit masks.
- Changing `insn_value_t` signedness would affect sign-expanded displacement and immediate interpretation.
- Because this is a low-level common header, even small type edits can break many decoder call sites.

## Test/Build Signals
- Successful compilation of `inat.c` and `insn.c` is the primary build signal.
- Decode tests involving signed byte, word, and dword immediates/displacements exercise the `insn_value_t` contract.
- Static checks should catch incompatible table initializers if `insn_attr_t` changes.
