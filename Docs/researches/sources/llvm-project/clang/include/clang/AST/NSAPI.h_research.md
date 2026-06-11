# Research: sources/llvm-project/clang/include/clang/AST/NSAPI.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/NSAPI.h`
- Purpose: caches and exposes Foundation/Objective-C API identifiers and selectors used by semantic analysis.
- Important symbols: enum families for class IDs and well-known method groups (`NSString`, `NSArray`, `NSDictionary`, `NSSet`, `NSNumber`); helpers to lazily intern selectors/identifiers; predicates for encoding constants, typedef identities (`BOOL`, `NSInteger`, `NSUInteger`), macro definition, and subclass relationships.
- Dependencies/configuration: depends on `ASTContext`, `IdentifierTable`, `Selector`, Objective-C interface decls, and expressions. The class owns mutable caches of `IdentifierInfo*` and `Selector`.
- Integration role: gives Sema/analysis code canonical access to Foundation spellings without hardcoding repeated selector construction logic everywhere, especially for literals, subscripting, boxing, and API-specific diagnostics.
- Risks: behavior is name-based and assumes the relevant Foundation APIs/macros/typedefs are present with expected spellings. Caches are mutable and lazily initialized, so thread-safety is not implied by this interface.
- Study notes: the method-kind enums effectively document which Cocoa APIs Clang treats specially. `getNSNumberFactoryMethodKind(QualType)` is a useful bridge from C type semantics to Objective-C literal lowering.
