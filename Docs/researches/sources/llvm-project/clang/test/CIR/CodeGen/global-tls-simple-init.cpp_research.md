# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-tls-simple-init.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-simple-init.cpp`
- Purpose: covers simpler TLS cases: constant-initialized ints, dynamic int init, TLS references, self-initialization, extern TLS definitions, maybe-inited wrappers, and wrapper selection in uses.
- Important symbols: `tls_int`, `tls_int_dyn`, `tls_int_ref`, `tls_int_self_init`, `definitely_inited`, `definitely_inited_dyn`, `maybe_inited`, `__tls_init`, `_ZTW*`, `_ZTH*`.
- Dependencies/integration: validates wrapper emission strategy, null-check on maybe-present init functions, centralized guard-based init ordering, and wrapper calls in `uses()`.
- Risks/study notes: comments admit current CIR always uses wrappers even for trivially initialized TLS; that is intentional test coverage for current behavior, not necessarily final optimization policy.
