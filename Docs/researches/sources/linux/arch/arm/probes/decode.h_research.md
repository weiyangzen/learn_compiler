# Research: sources/linux/arch/arm/probes/decode.h

## Purpose
This header defines the public contract for the ARM probe decoder framework. It exposes runtime helpers for PC writes and architecture quirks, describes the packed decode-table format, enumerates register-constraint classes, and declares the generic decoder entry point used by ISA-specific probe decoders.

## Important APIs/Data Structures
- `arm_probes_decode_init()` initializes runtime decode support.
- `bx_write_pc()`, `load_write_pc()`, and `alu_write_pc()` encode the architectural rules for writing PC and switching Thumb state.
- `is_writeback(insn)` identifies load/store encodings that update the base register.
- `enum decode_type` defines table entry kinds: table jump, custom decoder, simulate, emulate, OR, reject, and end.
- `enum decode_reg_type` describes operand constraints such as `ANY`, `NOPC`, `NOSPPC`, and `NOPCWB`.
- `REGS(...)` packs five register-constraint nibbles for bits 19..16, 15..12, 11..8, 7..4, and 3..0.
- `union decode_item` and the `decode_*` structs define the serialized table representation consumed by `probes_decode_insn()`.
- Macros such as `DECODE_TABLE`, `DECODE_CUSTOM`, `DECODE_SIMULATE`, and `DECODE_EMULATE` let ISA decoders declare table entries in type-checked form.
- `enum probes_insn` carries decoder results: rejected, accepted with slot, or accepted without slot.

## Control Flow
This header is declarative rather than executable, but it defines the flow model followed at runtime. A decoder scans a sequence of `decode_header` entries, matches instruction bits against `mask` and `value`, validates the encoded registers according to `REGS(...)`, and then either descends into a subtable, dispatches a custom decoder, installs a simulation handler, or prepares an emulated instruction slot.

The PC-write helpers encode a second critical flow rule: writing PC may update Thumb state and must use different semantics depending on whether the write came from load-like or ALU-like instructions and on the compiled or detected CPU architecture level.

## Dependencies
- ARM probe opcode and instruction abstractions from `asm/probes.h` and `asm/kprobes.h`.
- Register state from `asm/ptrace.h`.
- Linux fixed-width types and `stddef`.

## Integration Points
- `decode.c` implements `probes_decode_insn()` against the table format declared here.
- ISA-specific decode tables in `decode-arm.h` and `decode-thumb.h` are built entirely with the macros and enums from this header.
- Action handlers in `actions-*.c` rely on the canonical rewritten register ordering implied by `REGS(...)`.
- Checker implementations read `decode_header.type_regs` to infer operand usage and stack effects.

## Risks
- The table format is dense and bit-packed. Small mistakes in `REGS(...)` or `DECODE_*` macro arguments can produce valid builds with incorrect runtime decode behavior.
- Architecture-conditional macros hide runtime tests on some builds and hard-code behavior on others. Porting to unusual ARM build targets needs care.
- The distinction between `NOPC`, `NOPCX`, `NOSPPC`, and related testing-only variants matters for coverage accounting in the test harness.

## Test/Build Signals
- `test-core.c` has explicit table-structure validation and register-coverage tracking built around the types and macros defined here.
- The ARM and Thumb test suites indirectly validate the PC-write helpers by probing instructions that load or compute branch targets.
- Build-time architecture macros such as `__LINUX_ARM_ARCH__` and `CONFIG_THUMB2_KERNEL` materially change the exposed behavior, so configuration-specific testing matters.
