# Research: sources/llvm-project/clang/test/AST/ast-dump-msp430-attr.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-msp430-attr.c`
- **Purpose:** Minimal regression for MSP430-specific interrupt attribute AST dumping, including PCH serialization/deserialization.
- **Important symbols/config:** Runs once directly and once through `-emit-pch` / `-include-pch`; checks `MSP430InterruptAttr` attached to `FunctionDecl Test` declared with `__attribute__((interrupt(12)))`.
- **Dependencies/integration:** Depends on target triple `msp430-unknown-unknown` and Clang attribute serialization. Integration role is target-specific AST attribute stability.
- **Risks/study notes:** Tiny but ABI-relevant: target attributes affect calling convention and interrupt semantics. Good probe for whether target attrs survive AST import unchanged.
