# Research: sources/linux/arch/arm/probes/decode-arm.h

## Purpose
This header defines the ARM-mode probe decoder interface and the action taxonomy used by the ARM instruction decode tables.

## Important APIs/data structures
- `enum probes_arm_action` enumerates semantic action classes such as:
  - preload
  - branch immediate/register
  - `MRS`
  - multiply families
  - load/store families
  - data processing
  - media/bitfield/extend operations
  - block transfer
- Declares simulation helpers implemented in `decode-arm.c`:
  - `simulate_bbl`
  - `simulate_blx1`
  - `simulate_blx2bx`
  - `simulate_mrs`
  - `simulate_mov_ipsp`
- Exposes the top-level decode table:
  - `extern const union decode_item probes_decode_arm_table[];`
- Declares the public decoder entry point:
  - `arm_probes_decode_insn(...)`

## Control flow
- The enum provides the semantic bridge between table matches and handler/action arrays supplied to the shared probe decoder.
- `arm_probes_decode_insn` is the entry point that callers use after preparing an `arch_probes_insn`; the actual dispatch control is implemented in `decode-arm.c` and the shared `decode.h` framework.
- The simulation helper declarations show that some decode outcomes bypass instruction-slot emulation and instead execute C-level architectural effects.

## Dependencies
- Includes `decode.h`, which defines `probes_opcode_t`, `union decode_item`, `union decode_action`, `struct decode_checker`, and `struct arch_probes_insn`.
- Depends on `struct pt_regs` in the simulation-helper prototypes.

## Integration points
- This header is the type-safe boundary between generic probe code and ARM-specific decode implementation.
- The action enum is consumed indirectly by action tables elsewhere in the probe subsystem.
- `decode-arm.c` is the direct implementation peer for every symbol declared here.

## Risks
- Enum growth or reordering can silently break any action table indexed by `enum probes_arm_action`.
- The header exposes a raw top-level decode table, so consumers may come to depend on its exact structure rather than only the public decode function.
- The helper prototypes carry architecture-specific register semantics; mismatches with `struct pt_regs` expectations would be severe.

## Test/build signals
- Build signal is successful compilation of code that indexes action arrays with `NUM_PROBES_ARM_ACTIONS` and links against `decode-arm.c`.
- Interface tests should verify:
  - action-array sizing against `NUM_PROBES_ARM_ACTIONS`
  - visibility of `probes_decode_arm_table`
  - linkage of the simulation helpers and `arm_probes_decode_insn`
