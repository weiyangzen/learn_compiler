# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-using-macros.cpp

## Purpose
This file tests `modernize-use-using` behavior when macro involvement is not ignored, using `IgnoreMacros: false`.

## Important APIs/Data Structures
The file defines `CODE` as a whole typedef declaration, `Bar` as a typedef-name macro replacement, and `TYPEDEF` as a macro for the `typedef` keyword. It also forward-declares `struct Foo`.

## Control Flow
The source has three independent macro cases. A whole-declaration macro should warn but not be rewritten inside the macro definition. A macro-expanded alias name should fix to the expanded target name. A macro-expanded typedef keyword should warn but leave the invocation unchanged.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `modernize-use-using.IgnoreMacros: false`. No headers are required.

## Integration Points
This integrates with clang source-location handling for macro expansions, especially deciding whether a fix-it can be applied at a spelling location or should be suppressed.

## Risks
Macro edits are high-risk because rewriting inside definitions or expansions can alter unrelated call sites. The check must distinguish diagnosable macro usage from safely editable source text.

## Test/Build Signals
`CHECK-MESSAGES` assert warnings for all three cases. `CHECK-FIXES` ensure macro definitions remain intact, `typedef Foo Bar` becomes `using Baz = Foo`, and `TYPEDEF Foo Bak` is not rewritten.
