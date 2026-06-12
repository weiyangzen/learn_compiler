# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_asm.h

## Purpose
This header is the NFP microengine instruction encoding contract. It defines bit masks, enums, register abstractions, and function prototypes used to build and patch NFP instructions.

## Important APIs and Data Structures
- Opcode and field masks cover branches, branch-bit/branch-ALU, immediates, shifts, ALU, load-field, command, local CSR, context arbitration, and multiply instructions.
- `enum br_mask`, `enum immed_width`, `enum alu_op`, `enum cmd_tgt_map`, and related enums name hardware encodings.
- `typedef swreg` and helpers such as `reg_a()`, `reg_b()`, `reg_xfer()`, `reg_imm()`, and `reg_lm()` define an abstract software register format.
- `struct nfp_insn_ur_regs` and `struct nfp_insn_re_regs` are decoded operand bundles for unrestricted and restricted instructions.

## Control Flow
Runtime behavior is limited to inline register encoding/decoding and branch detection. Larger transformations are declared and implemented in `nfp_asm.c`.

## Dependencies
It depends on Linux bitfield helpers, bug/WARN helpers, and fixed-width types.

## Integration Points
`nfp_asm.c` implements the exported helpers. Consumers can use this header to construct instruction words for offload/JIT code and to compute ustore ECC before writing instructions.

## Risks
The many constants are hardware ABI. Incorrect values or misuse of local-memory index/extension bits can silently generate invalid instructions. `__enc_swreg_lm()` uses `WARN_ON` for invalid inputs but still returns an encoding, so callers must avoid invalid combinations.

## Test and Build Signals
Signals include compile coverage of all helper consumers and encoding tests that compare generated instruction words against known-good firmware assembler outputs.
