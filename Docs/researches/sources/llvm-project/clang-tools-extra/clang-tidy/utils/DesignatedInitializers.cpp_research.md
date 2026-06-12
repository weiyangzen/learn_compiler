# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/DesignatedInitializers.cpp

## Purpose
Computes implicit designator strings for initializer-list elements, helping checks reason about or rewrite aggregate initialization with designated initializers.

## Important APIs/Data Structures
Implements `getUnwrittenDesignators`. Internal structures include `AggregateDesignatorNames`, which iterates array indices, base classes, and fields, plus `collectDesignators`, which fills a `DenseMap<SourceLocation, std::string>`.

## Control Flow
`getUnwrittenDesignators` selects semantic initializer-list form and starts recursive collection. `collectDesignators` skips transparent or invalid lists, constructs aggregate designator iteration for the list type, skips implicit holes, avoids descending into explicitly written nested lists, recurses through brace-elided subobjects, and maps initializer begin locations to designator prefixes such as `.field` or `.outer.inner`. Array elements get `[index]` designators; base classes and reserved/anonymous field cases can suppress a designator.

## Dependencies
Depends on `DesignatedInitializers.h`, Clang C++ decl/type/init-list APIs, and `llvm::scope_exit`.

## Integration Points
Used by checks that add or validate designated initializer syntax. It bridges semantic initializer-list shape back to syntactic initializer locations.

## Risks
The mapping relies on `SourceLocation` correlation between semantic and syntactic forms. Reserved names, anonymous structs/unions, bases, and `std::array`-like single reserved fields require special handling and may not always produce valid C++ designators.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Expected tests are check-level initializer rewrite cases involving arrays, nested aggregates, brace elision, anonymous unions/structs, reserved fields, and explicit designated elements.
