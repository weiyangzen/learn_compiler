# Research: sources/linux/tools/objtool/include/objtool/check.h

## Purpose
Defines objtool's core instruction-analysis data model: per-instruction metadata, alternative instruction groups, branch/call helpers, and iteration APIs used by the checker and ORC generator.

## Important APIs/Data Structures
- `struct insn_state` combines CFI state with uaccess, direction-flag, noinstr, and instruction-state flags.
- `struct alt_group` models original and replacement alternative instruction regions plus byte-addressed CFI snapshots.
- `struct alternative` links alternative targets and classifies instruction, jump-table, and exception-table alternatives.
- `struct instruction` is the central decoded instruction record, with section/offset, type, jump/call targets, alternatives, stack ops, CFI, and visit flags.
- Helpers include `insn_func()`, `is_static_jump()`, `is_dynamic_jump()`, `is_jump()`, and `insn_call_dest()`.
- Iteration macros `sec_for_each_insn()` and `sym_for_each_insn()` wrap `find_insn()` and `next_insn_same_sec()`.

## Control Flow
The header itself has no executable top-level flow. Runtime users first decode ELF text into `struct instruction` records, then walk instructions by section or symbol. Branch classification helpers gate control-flow validation, while alternative groups let checkers reason about patched byte ranges and merged CFI states.

## Dependencies
Includes objtool CFI and architecture headers. It refers to ELF `struct section`/`struct symbol` types and architecture instruction type constants such as `INSN_JUMP_CONDITIONAL`.

## Integration Points
Used by objtool checking, disassembly tracing, ORC creation, special-section handling, and architecture backends. `objtool_disas_ctx`, `objtool_disas_insn()`, and `pv_ops_idx_off()` connect analysis data to diagnostics and paravirt handling.

## Risks
Bitfield packing in `struct instruction` is dense and easy to break when adding flags. Alternative-group CFI arrays are byte-offset-addressed, so length/offset mistakes can corrupt unwind metadata. `insn_call_dest()` intentionally hides dynamic destinations; callers must not assume all calls resolve to symbols.

## Test/Build Signals
Successful objtool builds validate this header through many consumers. Behavioral signals come from objtool check warnings, ORC generation, disassembly traces when enabled, and architecture-specific builds that provide instruction classifications.
