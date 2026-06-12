# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ObjCLocalizeStringLiteral.cpp

## Purpose
Implements the `ObjCLocalizeStringLiteral` tweak, wrapping an Objective-C string literal in `NSLocalizedString(..., @"")`.

## Important APIs/data structures
- `class ObjCLocalizeStringLiteral : public Tweak` stores the selected `ObjCStringLiteral`.
- Uses token-buffer expanded-to-spelled mapping to find literal token boundaries.

## Control flow
`prepare` gets the common selected node, climbs from a nested `StringLiteral` to its parent when needed, and succeeds for `ObjCStringLiteral`. `apply` maps the literal range to spelled tokens, inserts `NSLocalizedString(` before the first token and `, @"")` after the last token, and returns a main-file edit.

## Dependencies
Depends on `ParsedAST`, `Tweak.h`, Clang Objective-C expression AST, source manager, syntax tokens, and tooling replacements.

## Integration points
Registered as an Objective-C refactor tweak. It uses the normal tweak selection tree and main-file edit effect path.

## Risks
It does not check whether `NSLocalizedString` is available or already applied. Token mapping can fail for macro-generated literals, producing an error. The comment argument is always an empty Objective-C string.

## Test/build signals
Tests should cover selecting the Objective-C literal and nested C string part, macro/spelled-token failures, exact insertion points, and title/kind registration.
