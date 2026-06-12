# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/OverrideWithDifferentVisibilityCheck.cpp

## Purpose
Implements a C++ check that warns when a virtual override has different effective visibility than the overridden base method.

## Important APIs/Data Structures
Defines `isOperatorDecl` to filter operators and an `OptionEnumMapping` for `ChangeKind` values `any`, `widening`, and `narrowing`. Options include `DisallowedVisibilityChange`, `CheckDestructors`, `CheckOperators`, and `IgnoredFunctions`.

## Control Flow
The constructor reads options and regex ignore lists. `registerMatchers` matches virtual methods, optionally excluding destructors/operators, binds the derived class, base class, and each overridden function not ignored. `check` skips non-canonical derived methods, computes base paths, adjusts effective overridden access for inheritance access restrictions, applies widening/narrowing policy, and emits diagnostics plus notes for inheritance and base declaration locations.

## Dependencies
Uses clang AST matchers, C++ base path APIs, clang-tidy option enum mapping, regex-name matcher utilities, and option list parsing.

## Integration Points
Registered as `misc-override-with-different-visibility`; C++ only and fully configurable through clang-tidy options.

## Risks
Effective visibility through inheritance paths is subtle. Multiple override paths, ignored function regexes, and canonical declaration filtering must stay aligned to avoid duplicate or missed diagnostics.

## Test/Build Signals
Tests should cover public/protected/private overrides, inheritance access changes, narrowing versus widening options, destructors, operators, ignored function regexes, and multiple inheritance paths.
