# Research: sources/llvm-project/clang/include/clang/Sema/SemaObjC.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaObjC.h`
- Purpose: very large Objective-C semantic-analysis subsystem covering statements, declarations, expressions, ARC/bridging, properties, global method pools, attributes, protocol/type-argument syntax, and diagnostics.
- Important symbols: `SemaObjC` itself, `MethodPool`, `ReferencedSelectors`, `ObjCContainerKind`, numerous `ActOn*` builders, message-send builders/checkers, ARC conversion helpers, property synthesis/diagnostics, and many ObjC-specific attribute handlers.
- Dependencies: deep coupling to ObjC AST nodes, selectors, `NSAPI`, `Sema`, lookup/redeclaration machinery, ownership/result types, and several LLVM containers.
- Integration role: this is effectively a sema subsystem of its own, spanning parser actions, name lookup, method/type checking, ARC lifetime rules, literal lowering, and property synthesis policy.
- Risks/study notes: the header exposes extensive mutable global-ish state such as selector/method pools and cached Foundation declarations; message resolution, ARC bridging, and property synthesis are high-complexity areas where state ordering and diagnostic quality matter.
