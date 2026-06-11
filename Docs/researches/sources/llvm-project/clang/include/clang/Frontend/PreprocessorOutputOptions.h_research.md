# Research: sources/llvm-project/clang/include/clang/Frontend/PreprocessorOutputOptions.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/PreprocessorOutputOptions.h`
- Purpose: option container for `-E`/preprocessor-output modes.
- Important symbols/configuration: booleans for comments, line markers, `#line` style, macro printing, include/embed directive printing, include rewriting, module import rewriting, whitespace minimization, directives-only mode, and keeping system includes.
- Integration/risk/study notes: consumed by `DoPrintPreprocessedInput()` and preprocessing actions. Several flags interact in nontrivial ways (`RewriteIncludes`, `DirectivesOnly`, `KeepSystemIncludes`), so this struct is a key map of supported output transformations.
