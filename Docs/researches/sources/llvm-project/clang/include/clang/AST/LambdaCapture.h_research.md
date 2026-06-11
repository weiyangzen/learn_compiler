# Research: sources/llvm-project/clang/include/clang/AST/LambdaCapture.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/LambdaCapture.h`
- Purpose: defines the compact value type describing a single lambda capture.
- Important symbols: `LambdaCapture` stores either a captured `ValueDecl*`, a `this` capture, or a VLA-bound capture in `PointerIntPair<Decl*,3>`, with bits for implicitness, by-copy, and `this` discrimination; source location and pack-expansion ellipsis are stored separately.
- Dependencies/configuration: depends on `Decl.h`, `Basic/Lambda.h`, and LLVM pointer-tag storage.
- Integration role: used by lambda AST nodes/Sema/serialization to preserve capture kind, spelling, and source-loc details without needing a heavyweight node type.
- Risks: meaning depends on both pointer-nullness and bit flags; a null pointer is overloaded between `this` capture and VLA capture. `getCapturedVar()` asserts on misuse, so consumers must branch with `capturesVariable()/capturesThis()/capturesVLAType()` first.
- Study notes: `getCaptureKind()` is the semantic classifier, but the actual storage model is optimized for compactness. Pack-expansion support is explicit and separate from ordinary captures.
