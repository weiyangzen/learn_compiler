# Research: sources/llvm-project/clang/utils/TableGen/ClangOptionDocEmitter.cpp

Source group: `group-006134-d9ffc48234a8`
Grouped report: `Docs/researches/groups/group-006134-d9ffc48234a8_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangOptionDocEmitter.cpp`
- Purpose: Produces Sphinx/rST documentation for command-line options and option groups from Clang option TableGen records.
- Important symbols: `extractDocumentation()` builds a filtered group/option tree, handling `DocFlatten`, aliases, synthetic `no-` aliasing, and visibility filtering. Formatting helpers include `getSeparatorsForKind()`, `getNumArgsForKind()`, `emitOptionName()`, `emitOption()`, `emitGroup()`, and `emitDocumentation()`.
- Dependencies/configuration: Consumes `Option`, `OptionGroup`, and `GlobalDocumentation` records plus fields such as `Flags`, `Visibility`, `MetaVarName`, `HelpTextsForVariants`, `DocBrief`, `HelpText`, `Values`, and prefix lists. Uses rST escaping and Sphinx `.. option::` / `.. program::` directives.
- Integration role: Converts the same option metadata used for parsing into human-readable docs, preserving visibility masks and group nesting so documentation can be program-specific.
- Risks: Alias heuristics for `no-foo` / `Wno-bar` are string-based and may misclassify unusual names. Punctuation-only options are intentionally dropped because Sphinx cannot handle them. The static `NextSuffix` workaround for option-ID collisions is stateful and tightly coupled to one-process emission behavior. Group flattening assumes sane, acyclic parentage.
- Study notes: The visibility model is important: options are emitted only if their `Visibility` intersects the active documentation mask and they do not carry ignored flags. Read the output as “documentation view over the option DAG,” not as a parser model.
