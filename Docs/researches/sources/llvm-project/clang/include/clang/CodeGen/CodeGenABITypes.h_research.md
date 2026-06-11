# Research: sources/llvm-project/clang/include/clang/CodeGen/CodeGenABITypes.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CodeGen/CodeGenABITypes.h`
Purpose: public wrapper APIs for arranging and converting Clang function/type ABI representations. Important symbols: many `arrange*` helpers returning `CGFunctionInfo`, implicit constructor/destructor argument helpers, type conversion helpers, non-trivial C struct special member generation, ObjC protocol/direct-method helpers, and function-attribute setup. Dependencies: AST decl/type classes, `CGFunctionInfo`, LLVM IR types/attrs, `CodeGenModule`. Integration role: exposes ABI lowering logic to non-core clients and utility layers without direct access to `CodeGenTypes` internals. Risks/study notes: many APIs can synthesize code or require complete type information; `convertFreeFunctionType` explicitly returns null for incomplete/unlowerable function types.
