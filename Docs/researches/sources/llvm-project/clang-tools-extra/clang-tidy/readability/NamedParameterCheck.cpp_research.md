# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/NamedParameterCheck.cpp

## Purpose
Implements `readability-named-parameter`, which warns when function declarations or definitions contain unnamed parameters and suggests comment or plain-name insertions.

## Important APIs/Data Structures
The check stores `InsertPlainNamesInForwardDecls`. `UnnamedParams` is a small vector of function/index pairs so one diagnostic can attach fix-its for all unnamed parameters in a function. The fallback inserted name is `unused` unless a definition or overridden base method supplies a better name.

## Control Flow
`registerMatchers` binds every `functionDecl`. `check` skips declarations that have no relevant definition, defaulted/deleted functions, and non-overriding declarations without definitions. It scans parameters, skipping implicit parameters, already named parameters, postfix increment/decrement dummy `int`, invalid or macro locations, `testing::Unused`, `std::nullptr_t`, and parameters already documented with comments. It emits one diagnostic and inserts either ` /*name*/` or a plain name in eligible forward declarations.

## Dependencies
Uses AST matchers, `ASTContext`, function/method declaration APIs, source-manager character data, and clang-tidy option storage.

## Integration Points
Backs `NamedParameterCheck.h`. It uses overridden method information to borrow parameter names and definition lookup to copy implementation names into declarations.

## Risks
The check intentionally avoids overload analysis and cross-redeclaration consistency beyond copying from definitions/base methods. Raw source scanning for `/*` is simple but matches the style idiom it wants to preserve. Fix-it location correctness is important for complex parameter types such as function pointers.

## Test/Build Signals
Tests should cover forward declarations, definitions, overrides, postfix operators, comments, macros, `testing::Unused`, `nullptr_t`, complex declarators, and `InsertPlainNamesInForwardDecls`.
