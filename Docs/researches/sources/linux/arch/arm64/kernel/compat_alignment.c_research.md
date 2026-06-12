# Research: sources/linux/arch/arm64/kernel/compat_alignment.c

## Purpose
- Emulates selected unaligned AArch32 load and store sequences for compat tasks after alignment faults.

## Important APIs/data structures
- Instruction-decode macros classify ARM and Thumb load or store encodings.
- `do_alignment_ldrdstrd()` and `do_alignment_ldmstm()` implement the main ARM-side emulation handlers.
- `thumb2arm()`, `do_alignment_t32_to_handler()`, `alignment_get_arm()`, `alignment_get_thumb()`, and `do_compat_alignment_fixup()` provide decoding and top-level dispatch.

## Control flow
- On a compat alignment fault, `do_compat_alignment_fixup()` fetches the faulting ARM or Thumb instruction, chooses a handler, converts some Thumb encodings into equivalent ARM forms, and then performs user loads or stores with `get_user()` or `put_user()`.
- The handlers compute effective addresses, honor pre- or post-index and writeback semantics, update register state, and return a status code indicating whether the fault was fixed, re-faulted, or unsupported.

## Dependencies
- Depends on user access helpers, trap and exception headers, perf event reporting, and ARM compat register layout.

## Integration points
- Used from the compat trap path to preserve user-space behavior for older ARM binaries that expect kernel alignment fixups.

## Risks
- Instruction decoding is dense and highly stateful, so off-by-one bugs in register masks or address calculation can corrupt compat task state.
- The code explicitly reuses ARM handlers for converted Thumb forms, which is efficient but makes correctness depend on the translation layer.

## Test/build signals
- Triggered only for compat alignment-fault workloads; perf emulation counters and fault logs are the main runtime signals.
