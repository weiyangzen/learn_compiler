# Research: sources/llvm-project/clang/tools/include-mapping/gen_std.py

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/include-mapping/gen_std.py`
Purpose: command-line generator for include-mapping tables used by Clang tooling, built from offline cppreference archives.

Important symbols/configuration: parses `-cppreference` and `-symbols`; builds `parse_pages` for C++ subnamespaces or C pages; augments parsed results via `AdditionalHeadersForIOSymbols` and `GetCCompatibilitySymbols`; prints `SYMBOL(name, namespace, header)` records with a generated file header containing source archive modification date.

Dependencies/integration: depends on `cppreference_parser`, BeautifulSoup-backed parsing, and specific directory structure from cppreference archives. Output is intended for generated `.inc` files under Clang tooling includes.

Risks/study notes: ambiguous multi-header symbols are currently rejected with stderr warnings instead of encoded. The script hardcodes namespace page lists and compatibility rules, so standard-library evolution requires maintenance here.
