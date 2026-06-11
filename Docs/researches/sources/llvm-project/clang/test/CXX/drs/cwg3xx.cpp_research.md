# Research: sources/llvm-project/clang/test/CXX/drs/cwg3xx.cpp

Source group: `group-005095-46f833d3a5a8`
Grouped report: `Docs/researches/groups/group-005095-46f833d3a5a8_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg3xx.cpp`
Purpose: large semantic regression suite for CWG issues 300-399, driven by `-verify` across C++98 through C++2c. It exercises parsing, lookup, overload resolution, access control, template substitution, constant evaluation, linkage, destructor naming, exception matching, and version-gated DR behavior.

Important symbols/configuration: compatibility shims for `static_assert` and `__enable_constant_folding`, a local `std::enable_if`, and many per-issue namespaces (`cwg300`..`cwg399`) with `expected-*` diagnostics keyed to language modes. Builtins like `__is_trivially_constructible`, `__builtin_constant_p`, and `__is_pod` anchor implementation-specific behavior.

Dependencies/integration: relies on Clang test harness features `%clang_cc1`, `-verify-directives`, multi-prefix diagnostic expectations, and exception-enabled front-end parsing. It is a broad parser/Sema integration test rather than a focused unit, so many unrelated language subsystems are co-validated in one translation unit.

Risks/study notes: dense multi-DR packing makes failures noisy and can hide regressions behind earlier parse damage. Several `FIXME` comments document known bogus diagnostics or accepted-invalid cases, so this file also captures current implementation debt, not just standard intent. For study, group cases by subsystem: name lookup/destructor syntax (`cwg305`, `cwg399`), template dependence (`cwg314`, `cwg352`, `cwg398`), linkage (`cwg319`, `cwg341`, `cwg389`), and constant evaluation/object model (`cwg320`, `cwg367`, `cwg383`).
