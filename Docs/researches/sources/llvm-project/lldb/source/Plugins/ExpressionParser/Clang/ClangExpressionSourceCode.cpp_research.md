# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionSourceCode.cpp

## Purpose

`ClangExpressionSourceCode.cpp` generates the Clang source text LLDB parses for user expressions. It wraps the user body in helper declarations, macros, module imports, local-variable `using` declarations, and function/member/Objective-C method shells while preserving markers that identify the original user body.

## Important APIs and Data Structures

- `g_expression_prefix` defines LLDB's builtin expression prelude: common macros, fixed-width typedefs, `BOOL` defaults, and `printf`.
- `g_expression_suffix` and per-instance start/end markers bracket the original user body with `#line` directives.
- `AddMacroState` tracks debug macro file/line validity while replaying macro entries up to the current source line.
- `AddMacros` emits debug macro `#define`/`#undef` directives with redefinition warnings suppressed.
- `TokenVerifier` lexes the user body and records tokens to decide which locals are referenced.
- `AddLocalVariableDecls` and `AddLambdaCaptureDecls` emit `using $__lldb_local_vars::<name>;` declarations for referenced locals and lambda captures.
- `GetText` emits the final source; `GetOriginalBodyBounds` finds the original body in transformed source.

## Control flow

`GetText` starts by selecting target-specific `BOOL` definitions, collecting module macros from hand-loaded and optionally auto-imported modules, replaying debug macros visible at the current frame location, and optionally generating local-variable using declarations. If wrapping is enabled, it emits the common prefix, module macros, debug macros, target defines, caller prefix, explicit `@import` statements, and the tagged user body inside one of four wrapper shapes: free function, C++ member function, Objective-C instance method, or Objective-C static method. If wrapping is disabled, it returns the raw body.

For local injection, `AddLocalVariableDecls` tokenizes the expression, skips invalid synthetic names and implicit object variables handled by wrapper context, and emits using declarations only for referenced locals unless forced to add all. Lambda expressions with captured `this` use `ClangExpressionUtil::GetLambdaValueObject` to expose referenced captures through the local-vars namespace. `GetOriginalBodyBounds` later searches for the markers even after fix-it transformations.

## Dependencies

The implementation depends on Clang lexer, source manager, file manager, and qualifier APIs; LLVM string utilities and scope-exit; `ClangExpressionUtil`, `ClangModulesDeclVendor`, `ClangPersistentVariables`, LLDB debug macro, compile unit, block, stack frame, target, platform, variable-list, and stream utilities.

## Integration points

`ClangUserExpression` uses this source generator before `ClangExpressionParser` parses. `ClangExpressionDeclMap` resolves the emitted `$__lldb_class`, `$__lldb_objc_class`, and `$__lldb_local_vars` names. `ClangExpressionParser` diagnostic handling relies on `#line` markers and wrapper filenames to hide generated code and mark user input locations. Persistent module state supplies macros and module imports.

## Risks

Generated source must stay synchronized with declaration-map special names and wrapper function names. Token-based local injection can miss names hidden by macros or unusual syntax, while force-add-all increases lookup/import cost. Macro replay must avoid adding macros after the current source line or from the wrong include state. Wrapper `#line` markers are part of rewrite/body-bound detection, so changing them affects diagnostics and fix-it application. CV qualifier emission for C++ member wrappers must match context-class synthesis.

## Test/Build Signals

Build signals include compatibility with Clang lexer and LLDB debug macro/module APIs. Runtime signals include correct generated source for all wrap kinds, hidden wrapper diagnostics, local variable and lambda capture lookup, Objective-C `self`/`_cmd` handling, module macro availability, debug macro visibility, and successful body-bound recovery after applying fix-its.
