# Research: sources/llvm-project/clang/test/CXX/drs/cwg5xx.cpp

Source group: `group-005095-46f833d3a5a8`
Grouped report: `Docs/researches/groups/group-005095-46f833d3a5a8_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg5xx.cpp`
Purpose: broad `-verify` suite for CWG issues 500-599. It stresses friend visibility, dependent lookup, escape sequences, variadics, POD/triviality-era rules, template partial ordering, ADL, delete semantics, linkage, explicit specialization syntax, and destructor pseudo-calls.

Important symbols/configuration: local `size_t` and global `operator new` declaration exist partly to suppress unsourced diagnostics. Issue namespaces (`cwg500`..`cwg599`) include many standard-version gates, especially around deleted functions, alias templates, variadics, exception specs, and C++20/23 delete wording.

Dependencies/integration: front-end-only harness with `-verify-directives`; no external headers except stubbed `std::type_info`.

Risks/study notes: extremely dense and includes partial/open/fixme-marked issues, so it encodes both intended DR behavior and current implementation compromises. High-value study slices are specialization syntax (`cwg531`), friend/operator-new lookup (`cwg553`, `cwg557`), delete semantics (`cwg573`, `cwg599`), and type/linkage edge cases (`cwg580`, `cwg585`, `cwg591`).
