# Research: sources/linux/drivers/gpu/drm/vc4/vc4_qpu_defines.h

## Purpose
Defines the VC4 QPU instruction encoding vocabulary used by shader validation/disassembly code. It gives symbolic names for add/mul ALU operations, register read/write addresses, signal bits, muxes, condition codes, packing/unpacking modes, and bitfield masks in 64-bit QPU instructions.

## Important APIs/Data Structures
- `enum qpu_op_add`, `enum qpu_op_mul`: ALU operation encodings.
- `enum qpu_raddr`, `enum qpu_waddr`: special read/write register addresses and accumulator aliases.
- `enum qpu_sig_bits`: instruction signal values such as thread switch, program end, TMU loads, load-immediate, and branch.
- `enum qpu_mux`, `enum qpu_cond`, `enum qpu_pack_mul`, `enum qpu_pack_a`, `enum qpu_unpack_r4`: operands, predicate, and pack/unpack encodings.
- `QPU_MASK()` and `QPU_GET_FIELD()`: 64-bit field extraction helpers.
- `QPU_*_SHIFT/MASK` and flags such as `QPU_PM`, `QPU_BRANCH_REL`, `QPU_SF`, `QPU_WS`: raw instruction layout.

## Control Flow
This header has no executable control flow. Consumers use the enums and masks to decode or validate QPU instruction words.

## Dependencies
- Requires standard integer types (`uint64_t`, `uint32_t`) from included compilation context.
- Does not include VC4 register headers and is intentionally focused on shader instruction encoding.

## Integration Points
- Shader validation code can use these definitions to identify legal signals, register hazards, branch/load-immediate formats, and uniform/TMU/VPM access.
- Any compiler, assembler, or debug path in the VC4 driver tree can share these names instead of hard-coded bit positions.

## Risks
- Instruction field constants must match VC4 QPU hardware exactly; a wrong mask can silently misdecode shader behavior.
- `QPU_MASK()` shifts a 64-bit literal by field width, so callers must keep fields within 0..63 and avoid full-width overflow patterns.
- The header is declarative; it does not enforce instruction legality by itself.

## Test/Build Signals
- Build signal is successful inclusion by shader-related code with expected integer typedefs available.
- Functional signals come from shader validation tests and any QPU disassembly/encoding round trips that compare decoded fields against known instruction words.
