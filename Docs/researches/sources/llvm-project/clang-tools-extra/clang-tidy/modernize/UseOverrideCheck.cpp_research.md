# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseOverrideCheck.cpp

## Purpose
Implements `modernize-use-override`, adding `override` to overriding methods and removing redundant `virtual`/`override` combinations.

## Important APIs/Data Structures
Uses `CXXMethodDecl`, `OverrideAttr`, `FinalAttr`, lexer tokenization through `parseTokens`, and options controlling destructor/template handling and keyword spellings.

## Control Flow
The matcher binds overriding methods, optionally excluding destructors and template instantiations. `check` resolves instantiated methods to patterns, skips implicit/macro/out-of-line methods, inspects written `virtual`, `override`, and `final`, decides whether a diagnostic is needed, inserts configured override spelling after the function type when absent, removes redundant `override` when final is present and not allowed, and re-lexes tokens to remove written `virtual`.

## Dependencies
Depends on lexer utilities, AST context/matchers, token lexing, and source manager file ranges.

## Integration Points
Registered as `modernize-use-override`. Options are `IgnoreDestructors`, `IgnoreTemplateInstantiations`, `AllowOverrideAndFinal`, `OverrideSpelling`, and `FinalSpelling`.

## Risks
Precise `virtual` removal depends on re-lexing source until the declaration body or semicolon. Custom `OverrideSpelling` only gets a fix-it if the macro is defined. Out-of-line and macro methods are skipped.

## Test/Build Signals
Tests should cover missing override, virtual-only, final-only, virtual+override, override+final with option toggles, custom spellings, destructors, template instantiations, macros, and out-of-line methods.
