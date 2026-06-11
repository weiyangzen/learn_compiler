# Research: sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIParser.cpp

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIParser.cpp`
This is the main parser for machine-instruction text inside MIR bodies and for standalone operand/reference snippets. It also owns target/function-local parsing state caches (`PerTargetMIParsingState`, `PerFunctionMIParsingState`) used to resolve registers, opcodes, reg masks, subregister indices, target flags, IR slots, basic blocks, stack objects, metadata, and virtual register declarations.

Important symbols/configuration:
- `PerTargetMIParsingState` lazily builds name-to-object maps from `TargetInstrInfo`, `TargetRegisterInfo`, and `RegisterBankInfo`; `setTarget` invalidates them on subtarget changes.
- `PerFunctionMIParsingState` tracks per-function slots: virtual registers, MBB ids, stack objects, constant pool entries, jump tables, machine metadata nodes, and IR slot maps.
- `MIParser` exposes both full-body parsing (`parseBasicBlockDefinitions`, `parseBasicBlocks`, `parse`) and many standalone parsers (`parseRegisterReference`, `parseMDNode`, `parsePrefetchTarget`, etc.).
- Operand parsing is broad: registers with flags/types/ties, immediates, IR constants, LLT types, MBBs, frame indices, globals, symbols, metadata, CFI instructions, predicates, shuffle masks, target indices, inline asm symbolic operands, lane masks, reg masks, and memory operands with AA/atomic metadata.
- Machine-instruction decoration parsing includes pre/post symbols, heap alloc markers, `pcsections`, `mmra`, `cfi-type`, deactivation symbols, debug instruction numbers, debug locations, and `::` memory operands.

Dependencies are extensive: LLVM IR parser/slot mapping, CodeGen machine IR classes, MC CFI/DWARF support, target interfaces, and MIR formatter hooks. Integration role is central: this is the concrete bridge from textual MIR syntax into populated `MachineInstr`, `MachineMemOperand`, `MachineBasicBlock`, and metadata structures.

Risks/study notes:
- Parser correctness depends heavily on lexer tokenization and on target-provided serializers/deserializers (`getSerializable*`, `getMIRFormatter`, custom PSV parsing).
- There are multiple two-phase workflows: block definitions are parsed before instructions; machine metadata allows forward references; virtual registers may be declared in YAML then refined in operands.
- Some validation is intentionally partial and deferred to verifier (`MF.verify`, machine verifier); the parser often constructs objects first and checks semantic consistency later.
- There are visible typo/maintenance signals (`AddFalthroughFrom`, several FIXME/TODOs) that mark areas where behavior is legacy or intentionally incomplete, especially around bundles, duplicate attributes, custom symbols, and target-specific extensions.
