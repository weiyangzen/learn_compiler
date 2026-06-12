# Research: sources/linux/tools/objtool/check.c

## Purpose

`check.c` is objtool's core analysis and annotation engine. It decodes object text into instructions, builds control-flow and alternative edges, tracks CFI stack state, validates kernel rules, and creates generated metadata sections for ORC, ftrace, static calls, retpolines, rethunks, IBT, prefixes, checksums, and related features.

## Important APIs and Data Structures

- Public entry points include `check()`, `find_insn()`, `objtool_disas_insn()`, and `pv_ops_idx_off()`.
- Important state includes `struct instruction`, `struct cfi_state`, `struct insn_state`, `struct alternative`, `struct alt_group`, `struct objtool_file`, symbols, sections, and relocations.
- Major passes include `decode_sections()`, `decode_instructions()`, `add_special_section_alts()`, `add_jump_destinations()`, `add_call_destinations()`, `add_jump_table_alts()`, `read_unwind_hints()`, `read_annotate()`, `validate_functions()`, `validate_unwind_hints()`, `validate_retpoline()`, `validate_unrets()`, `validate_ibt()`, `validate_sls()`, and `check_abs_references()`.
- Metadata creators include static call, retpoline, return-site, CFI, mcount, direct-call, prefix, checksum, and IBT sealing sections.

## Control Flow

`check()` initializes disassembly support, architecture initial CFI, CFI hash tables, and checksum debugging. It then calls `decode_sections()`, which marks rodata/noinstr/init sections, initializes pv_ops tracking, classifies symbols, decodes instructions, applies ignore and annotation metadata, attaches special alternatives, resolves jumps and calls, finds switch jump tables, reads unwind hints, marks holes, and applies late annotations.

Validation then runs according to options. Branch validation recursively walks functions and alternatives, records CFI at each instruction, updates CFI from decoded stack operations, checks returns/calls/sibling calls, validates noinstr/uaccess/direction-flag rules, and later checks unreachable instructions. Independent passes validate retpolines, rethunk untraining, IBT targets, SLS traps after returns/indirect jumps, and absolute relocations. Finally, selected metadata sections are created and ORC output is generated.

## Dependencies

`check.c` depends on architecture hooks from `arch.h`, ELF symbol/relocation helpers, special-section parsing, ORC generation, disassembly diagnostics, Linux list/hash utilities, objtool annotations, unwind hints, and global `opts` from `builtin-check.c`.

## Integration Points

Architecture decoders provide instruction types and stack operations. `elf.c` supplies all section, symbol, relocation, and write helpers used for both analysis and generated metadata. `disas.c` provides verbose traces and warning disassembly. `special.c` implementations provide arch switch-table and alternative behavior. ORC generation consumes the CFI states assigned here.

## Risks

Pass ordering is critical: alternatives must be attached before branch validation, intra-function call annotations must run before call resolution, unwind hints must be read after jumps/calls are known, and holes must be marked after destination resolution. CFI propagation across alternatives can report conflicts if replacement lengths or fake NOPs are wrong. Many checks are heuristic around compiler output, sanitizer dead code, jump tables, pv_ops, and embedded thunk instructions.

## Test and Build Signals

Signals include clean objtool runs for representative kernel objects under `--stackval`, `--orc`, `--noinstr`, `--retpoline`, `--rethunk`, `--ibt`, `--sls`, `--mcount`, and `--static-call`; stable warning counts; valid generated sections and relocations; useful `--trace`/`--verbose` diagnostics; and no unexpected unreachable or stack-state mismatch warnings for known-good compiler output.
