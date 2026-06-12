# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_asm.c

## Purpose
This file implements helpers for manipulating NFP microengine instruction encodings, especially branch offsets, immediates, software-register-to-hardware-register translation, and ustore ECC generation.

## Important APIs and Data Structures
- `cmd_tgt_act[]` maps command target enums to token/target-command encodings.
- `br_get_offset()`, `br_set_offset()`, and `br_add_offset()` read and mutate branch target fields.
- `immed_get_value()`, `immed_set_value()`, and `immed_add_value()` manipulate modifiable immediate instructions.
- `swreg_to_unrestricted()` and `swreg_to_restricted()` convert abstract `swreg` operands to instruction operand fields.
- `nfp_ustore_check_valid_no_ecc()` validates instruction bit width and `nfp_ustore_calc_ecc_insn()` appends ECC bits.

## Control Flow
Encoding helpers validate whether an instruction/register form is legal, emit `pr_err()` on invalid combinations, and fill output structs with operand numbers, swap flags, destination bank, immediate flags, and local-memory extension flags. ECC generation computes parity against a fixed set of polynomial masks and shifts the result above the operation bits.

## Dependencies
It depends on Linux bitfield, bit counting, errno, kernel logging, and the constants/types from `nfp_asm.h`.

## Integration Points
The header suggests use by NFP BPF/JIT or firmware instruction construction paths outside this listed subset. Within this subset it pairs directly with `nfp_asm.h`.

## Risks
Instruction encoding is bit-exact; small mask or bank-selection mistakes produce invalid firmware instructions. Some invalid register conversions log errors but return zero encodings, so callers must also honor `-EFAULT` returns from top-level conversions. Immediate modification only supports non-inverted, unshifted, full-width immediates.

## Test and Build Signals
Useful tests are unit-style encoding checks for branch offsets, immediate mutation, restricted/unrestricted register combinations, invalid local-memory modes, and known ECC vectors. Build signal is successful compilation wherever NFP assembly helpers are linked.
