# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ASTTests.cpp

## Purpose
`ASTTests.cpp` validates clangd AST helper functions that recover deduced types, template instantiations, qualifications, printable types, nesting depth, attributes, reserved names/scopes, and preferred include directives.

## Important APIs/Data Structures
The tests exercise `getDeducedType()`, `getOnlyInstantiation()`, `getContainedAutoParamType()`, `getQualification()`, `printType()`, `isDeeplyNested()`, `getAttributes()`, `hasReservedName()`, `hasReservedScope()`, and `preferredIncludeDirective()`. Fixtures are built with `TestTU`, `ParsedAST`, `Annotations`, `SourceManagerForFile`, `DynTypedNode`, and Clang declaration/type nodes.

## Control Flow
Each gTest constructs small C++ or Objective-C snippets, builds a `ParsedAST`, locates annotated points or declarations, invokes the helper under test, and compares exact strings, nullability, attributes, or enum values. Deduced-type cases cover `auto`, `decltype`, generic lambdas, abbreviated function templates, concepts, initializer lists, aliases, pointers, and references. Later tests cover namespace qualification contexts, type printing from insertion locations, lexical nesting depth, implicit versus explicit attributes, reserved identifiers, and `#include` versus `#import` selection.

## Dependencies
The file depends on clangd `AST.h`, `ParsedAST`, `Annotations`, `TestTU`, and `index/Symbol.h`, plus Clang AST declarations, attributes, type traits, source manager, and gMock/gTest. Some cases require `-std=c++20` or Objective-C header language flags.

## Integration Points
These helpers are used across clangd UI features such as hover, tweaks, include insertion, type expansion, code actions, symbol filtering, and Objective-C import behavior. The tests provide regression coverage for the utility layer beneath those higher-level features.

## Risks
Many expectations compare exact printed type or declaration strings, so Clang printing-policy changes can affect results. Template and generic-lambda deduction behavior depends on AST instantiation heuristics. Platform-specific implicit attributes are tolerated in places, but new implicit attributes or language defaults may still shift expectations.

## Test/Build Signals
The file is listed in `ClangdTests`. Passing signals are successful gTest cases under names such as `GetDeducedType.KwAutoKwDecltypeExpansion` and `ClangdAST.*`. Build requires the clang AST/Sema libraries and test helpers linked into the clangd unittest target.
