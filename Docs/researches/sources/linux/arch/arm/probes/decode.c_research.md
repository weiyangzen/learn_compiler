# Research: sources/linux/arch/arm/probes/decode.c

## Purpose
This file provides the shared ARM probe decoder runtime support that is independent of the ISA-specific decode tables. It initializes architecture-dependent probing behavior, exposes condition-code evaluators, rewrites instructions for emulation, validates encoded register operands, runs checker hooks, and drives the table-based decode engine used by ARM and Thumb probe preparation.

## Important APIs/Data Structures
- `arm_probes_decode_init()` performs boot-time setup for decoder state such as `str_pc_offset`, `load_write_pc_interworks`, and `alu_write_pc_interworks`.
- `probes_condition_checks[16]` maps ARM condition codes to small CPSR predicate helpers such as `__check_eq`, `__check_gt`, and `__check_al`.
- `prepare_emulated_insn()` and `set_emulated_insn()` build the instruction slot contents used when a decoded instruction must be executed via an out-of-line trampoline.
- `decode_regs()` validates register constraints encoded in `decode.h` tables and optionally rewrites register fields to the canonical scratch-register layout used by emulation handlers.
- `run_checkers()` dispatches optional checker arrays that annotate or reject decoded instructions before final acceptance.
- `probes_decode_insn()` is the central table interpreter. It consumes `union decode_item` streams and produces `INSN_REJECTED`, `INSN_GOOD`, or `INSN_GOOD_NO_SLOT`.
- State written into `struct arch_probes_insn` includes `stack_space`, `register_usage_flags`, `insn_handler`, and prepared slot instructions.

## Control Flow
Initialization starts in `arm_probes_decode_init()`, which computes or confirms architecture quirks that later handlers need for PC-relative load/store semantics and interworking behavior.

At decode time, `probes_decode_insn()` optionally calls `prepare_emulated_insn()` when an instruction slot is needed. It then walks a concatenated decode table entry by entry, checking `(insn & mask) == value`, validating register fields through `decode_regs()`, and interpreting the entry type.

`DECODE_TYPE_TABLE` recurses by redirecting iteration into a subtable. `DECODE_TYPE_CUSTOM` runs checker hooks and then delegates to a custom decoder function. `DECODE_TYPE_SIMULATE` records a handler and returns `INSN_GOOD_NO_SLOT`. `DECODE_TYPE_EMULATE` either lets a custom decoder decide the result or, in normal emulation mode, stores the handler and patched instruction bytes before returning `INSN_GOOD`. `DECODE_TYPE_OR` carries forward a prior match into the next non-OR action. End-of-table or explicit reject paths fail with `INSN_REJECTED`.

## Dependencies
- Linux ARM register and CPSR definitions from `asm/ptrace.h`.
- Architecture detection from `asm/system_info.h`.
- Decode table types and register classes from `decode.h`.
- `struct arch_probes_insn` and opcode helpers from ARM probe headers included transitively.
- Thumb-specific slot formatting under `CONFIG_THUMB2_KERNEL`.

## Integration Points
- `core.c` calls `arm_probes_decode_init()` during `arch_init_kprobes()` and uses `probes_decode_insn()` indirectly through ISA-specific decoder frontends.
- ISA-specific decode tables in `decode-arm.h` and `decode-thumb.h` depend on the register-rewrite and checker conventions implemented here.
- Action files rely on the canonical rewritten register layout established by `decode_regs()`.
- Checker arrays from `checkers-*.c` plug into `run_checkers()` to derive stack usage and register usage metadata for optimization and safety checks.

## Risks
- `decode_regs()` silently rewrites register fields when `modify` is true; incorrect table metadata can route emulation handlers to the wrong logical operands.
- The `matched` state used with `DECODE_TYPE_OR` is subtle; malformed tables can accidentally widen matches.
- PC and interworking behavior depend on architecture-specific runtime probes. A mismatch in `str_pc_offset` or interworking detection would corrupt probed control flow.
- `register_usage_flags` defaults to all bits set to block unsafe optimization. Missing checker coverage degrades optimization rather than correctness, but incorrect checker data can enable unsafe direct execution.

## Test/Build Signals
- `test-core.c` contains structural validation for decode tables and coverage accounting that exercises this interpreter logic.
- `test-arm.c` and `test-thumb.c` generate broad instruction coverage against the decode tables that ultimately flow through this file.
- `Makefile` links this decoder support into ARM kprobes through the architecture-specific objects under `kprobes/`.
