# Research: sources/llvm-project/clang/include/clang/AST/Attr.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/Attr.h`
Purpose: base attribute hierarchy plus generated concrete attribute classes from `Attrs.inc`. Important symbols include `Attr`’s packed state bits (`AttrKind`, `Inherited`, `IsPackExpansion`, `Implicit`, `IsLateParsed`, `InheritEvenIfAlreadyPresent`), ASTContext-only allocation, subtype families (`TypeAttr`, `InheritableAttr`, `ParameterABIAttr`, etc.), `clone`, `isEquivalent`, and the `ParamIdx` encoding helper. Integration role: attributes are attached broadly across decls/statements/types and feed diagnostics, codegen ABI behavior, HLSL/OpenMP features, and structural equivalence. Risks/study notes: normal `new/delete` are deliberately trapped, classof ranges depend on generated attr kind intervals, and `ParamIdx`’s serialized bit-packing is compact but brittle enough that the static-size assertion matters.
