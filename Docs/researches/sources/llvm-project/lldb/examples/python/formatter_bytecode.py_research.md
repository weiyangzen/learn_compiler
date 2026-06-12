# Research: sources/llvm-project/lldb/examples/python/formatter_bytecode.py

## Purpose
This module specifies, assembles, disassembles, interprets, and compiles LLDB data formatter bytecode. It supports converting a constrained assembly language or a limited Python formatter subset into binary records for `__lldbformatters` sections, plus C/Swift source embeddings.

## Important APIs/Data Structures
Global opcode and selector tables are built by `define_opcode` and `define_selector`, creating both numeric constants such as `op_dup`/`sel_summary` and reverse lookup maps. `SIGNATURES` maps formatter entry points such as `summary`, `get_num_children`, and `update` to binary IDs.

`BytecodeSection` models one serialized formatter section with `type_name`, `flags`, and `(signature, bytecode)` bodies. It writes binary records and source forms through `_CBuilder` and `_SwiftBuilder`.

Assembler APIs are `_tokenize`, `_segment_by_signature`, `assemble_file`, `assemble`, and `assemble_tokens`. Disassembler APIs are `disassemble_file` and `disassemble`. `interpret` executes bytecode against control/data stacks and calls selected SBValue-like methods. `Compiler(ast.NodeVisitor)` lowers a small subset of Python formatter code into assembly, raising `CompilerError` with source line context.

## Control Flow
Assembly tokenizes input, groups tokens by `@signature:` labels, emits stack-machine bytecode, and wraps it in a `BytecodeSection`. Disassembly reads the binary section version and ULEB sizes, decodes each signature body, and reconstructs assembly text. Interpretation walks bytecode with an execution-frame stack for blocks, manipulating data/control stacks and dispatching selector calls.

Compilation parses a Python source file with `ast`, visits top-level formatter functions and formatter classes, compiles class methods in a fixed order so attributes are known before getter methods, tracks locals/attributes as stack slots, and emits assembly operations for supported constants, calls, comparisons, assignments, ifs, and returns. `_main` selects compile, assemble, or disassemble CLI mode and writes binary/C/Swift output.

## Dependencies
The module is mostly standard-library Python: `ast`, `argparse`, `dataclasses`, `io`, `re`, `textwrap`, `typing`, and `unittest` for embedded tests. It deliberately removes its own directory from `sys.path` to avoid the local `types.py` shadowing the standard `types` module. Runtime interpretation expects SBValue-like objects for selector calls.

## Integration Points
The binary writer targets LLDB formatter sections: Mach-O `__DATA_CONST,__lldbformatters` or `.lldbformatters` elsewhere. The C and Swift emitters generate source declarations that can be compiled into programs. The compiler maps common LLDB data formatter Python methods to bytecode signatures.

## Risks
Many encoding paths still have FIXME comments: block lengths and literal integers are single-byte rather than general ULEB-sized values in some assembler/interpreter paths. `count_fmt_params` compares parsed field names as strings to an integer, which is suspicious. `_COMPS` maps `ast.GtE` to `"=>"`, while the opcode table defines `">="`, likely breaking greater-equal compilation. The compiler supports only a narrow Python subset and intentionally rejects loops, imports, general functions, containers, and many expressions.

## Test/Build Signals
The file contains embedded `unittest` coverage gated by `-t`/`--test`. It tests assembly/disassembly round trips, simple interpretation, binary section round trips, duplicate-signature rejection, and C source emission. Useful command signals include `python3 formatter_bytecode.py -t`, assemble/disassemble round trips on sample assembly, and compiling a small supported formatter with `--compile --type-name ...`.
