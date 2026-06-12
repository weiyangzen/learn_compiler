# Research: sources/linux/tools/perf/util/disasm.c

## Purpose
This file turns machine code or external disassembler output into perf annotation lines. It discovers architecture-specific instruction semantics, parses calls/jumps/moves/locks and raw operands, invokes objdump/capstone/LLVM/libbfd paths, and attaches formatted disassembly to a symbol's annotation source list.

## Important APIs/data structures
- `arch__find()` maps ELF `e_machine`/`e_flags` plus optional CPU ID to a cached `struct arch`.
- `arch__associate_ins_ops()` lets architecture code add mnemonic-to-operation mappings dynamically.
- Global `ins_ops` instances (`call_ops`, `jump_ops`, `mov_ops`, `lock_ops`, `ret_ops`, `nop_ops`, etc.) provide parse, free, and print callbacks.
- `disasm_line__new()`, `disasm_line__free()`, and `disasm_line__scnprintf()` allocate, parse, release, and render one annotated line.
- `symbol__disassemble()` is the top-level entry for populating a symbol's annotation from raw reads, objdump, capstone, LLVM, or libbfd.
- `expand_tabs()` normalizes objdump/source lines so annotation columns remain stable.

## Control flow
Architecture discovery first checks a static sorted cache; on a miss it calls the appropriate `arch__new_*()` constructor, appends the result, and re-sorts the cache. Disassembly lines are built from `annotate_args`: non-instruction lines get offset `-1`, while instruction lines are parsed into mnemonic and raw operands, then matched to `ins_ops`. Call and jump parsers translate objdump addresses through `map` and `thread` maps to find target symbols and decide whether a jump stays inside the current function. `symbol__disassemble()` resolves a readable DSO filename, handles kcore extraction or compressed modules, chooses a backend, parses backend output into `disasm_line` objects, and appends them to the annotation list.

## Dependencies
This file is tightly coupled to perf annotation, symbol, map, DSO, thread, namespace, build-id, srcline, capstone, LLVM, libbfd, and subcommand process helpers. It also depends on ELF constants, regex support for source line parsing, objdump availability when external disassembly is selected, and optional architecture-specific constructors declared in `disasm.h`.

## Integration points
The main integration point is symbol annotation: `symbol__disassemble()` fills `symbol__annotation(sym)->src->source`. DSO integration provides binary path resolution, decompression, raw byte reads, and object-code type checks. Map/thread integration maps objdump addresses back to runtime addresses for call/jump symbol resolution. Architecture modules integrate by supplying `struct arch` definitions and mnemonic operation tables.

## Risks
External objdump command construction and parsing are sensitive to path quoting, disassembler style flags, source interleaving, and architecture-specific output syntax. Address translation can be wrong if map boundaries or symbol sizes are incomplete; the jump parser explicitly treats some outside jumps as call-like when symbol boundaries are unreliable. The static architecture cache is mutated without an obvious global lock. PowerPC has a special raw-instruction path, so changes to generic parsing may not cover it. Snapshot-level build risks visible in this file include duplicated or malformed-looking fragments in the inspected source, so compilation is an important validation step.

## Test/build signals
Build signals include successful compilation with and without optional libbfd, capstone, LLVM, libdw, and architecture backends. Behavioral tests should cover objdump parsing with source lines, tab expansion, call target resolution, inside/outside jump formatting, lock-prefixed instructions, PowerPC raw parsing, compressed kernel modules, kcore extraction, BPF fallback paths, and error messages from `symbol__strerror_disassemble()`.
