# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/DefinitionsInHeadersCheck.cpp

## Purpose
Implements a check for non-inline externally linked function and variable definitions in header files, because such definitions can cause ODR violations.

## Important APIs/Data Structures
The custom matcher `usesHeaderFileExtension` asks `utils::isExpansionLocInHeaderFile` whether a declaration location is in a configured header extension. The primary matched node is a `NamedDecl` that is either a non-deleted function definition or variable definition.

## Control Flow
`registerMatchers` binds matching definitions in headers. `check` skips uncompilable translation units and invalid declarations, then filters internal linkage and anonymous namespace declarations. Function handling exempts inline functions, function templates, template instantiations, and member functions of class templates. Non-main functions receive an `inline` insertion note. Variable handling exempts variable templates, static data members of dependent contexts, template instantiations, local/static locals, inline variables, and partial specializations.

## Dependencies
Depends on clang AST matchers, `ASTContext`, file extension utilities, and Clang declaration APIs for linkage and template specialization state.

## Integration Points
Registered by the misc module as `misc-definitions-in-headers`. It uses clang-tidy header extension configuration inherited from `ClangTidyCheck`.

## Risks
Header detection is extension-based unless configured otherwise. Linkage/template exemptions are conservative but complex, and the inline fix-it is unsafe for `main`, so that case is explicitly skipped.

## Test/Build Signals
Tests should exercise headers versus source files, inline/function-template exemptions, variables, class-template members, `main`, anonymous namespaces, and extension configuration.
