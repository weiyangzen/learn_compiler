# Research: sources/llvm-project/clang/lib/Options/OptionUtils.cpp

Source group: `group-004950-3dd4e21ab13e`
Grouped report: `Docs/researches/groups/group-004950-3dd4e21ab13e_research.md`

## `sources/llvm-project/clang/lib/Options/OptionUtils.cpp`
- Purpose: provides helper parsers and path utilities for command-line options.
- Important symbols: `getLastArgIntValueImpl` underlies `getLastArgIntValue` and `getLastArgUInt64Value`; `parseMPreferVectorWidthOption` validates `-mprefer-vector-width=` allowing `"none"` or a decimal integer; `getRefinementStep` parses the optional `:<digit>` suffix used by reciprocal options; `parseMRecipOption` validates, canonicalizes, and de-duplicates `-mrecip` spellings including negation and implicit float-suffix expansion; `GetResourcesPath` computes Clang’s resource directory from either a binary path or `argv[0]`/`MainAddr`.
- Dependencies: diagnostics, version/config macros (`CLANG_RESOURCE_DIR`, `CLANG_INSTALL_LIBDIR_BASENAME`, `CLANG_VERSION_MAJOR_STRING`), LLVM `ArgList`, filesystem/path helpers.
- Integration role: sits between raw driver arguments and downstream compilation configuration, and also centralizes resource-directory path construction so module hashes and related consumers use identical strings.
- Risks: option parsing is deliberately strict and emits driver diagnostics on malformed inputs; `parseMRecipOption` has nontrivial normalization rules that can reject duplicates/ambiguous suffixes; resource-path computation is platform/layout sensitive, and the comment explicitly warns that string normalization affects embedded module hashes.
- Study notes: the resource path logic distinguishes configured absolute vs relative resource dirs and otherwise derives `../lib/clang/<major>` from the executable or library location.
