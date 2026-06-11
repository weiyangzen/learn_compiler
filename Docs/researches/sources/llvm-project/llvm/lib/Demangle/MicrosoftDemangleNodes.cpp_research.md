# Research: sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangleNodes.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangleNodes.cpp`
- Purpose: pretty-printer for the MSVC demangle AST, turning node trees into C++-like output strings.
- Important symbols: `Node::toString`, `FunctionSignatureNode::outputPre/outputPost`, `PointerTypeNode::outputPre/outputPost`, `VariableSymbolNode::output`, `IntrinsicFunctionIdentifierNode::output`, `SpecialTableSymbolNode::output`.
- Dependencies/configuration: depends on `MicrosoftDemangleNodes.h` and `Utility.h`; formatting is controlled by `OutputFlags` such as `OF_NoCallingConvention`, `OF_NoReturnType`, `OF_NoVariableType`, `OF_NoTagSpecifier`.
- Integration role: this is the rendering half of the demangler. `llvm::microsoftDemangle` in the parser file builds the AST, then calls `AST->output`.
- Risks: correctness depends on C++ declarator-printing order, especially around function pointers, arrays, thunks, cv/ref qualifiers, and member pointers. `outputSpaceIfNecessary` is a small but critical token-spacing heuristic.
- Study notes: the code mirrors C++ declarator grammar by splitting nodes into `outputPre` and `outputPost`. That pattern is the key to understanding how complex nested types print correctly.
