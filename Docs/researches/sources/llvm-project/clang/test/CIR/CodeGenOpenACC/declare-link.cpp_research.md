# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-link.cpp

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-link.cpp`
- Purpose: checks CIR lowering for `#pragma acc declare link`, especially that linked variables get entered into ACC state without the delete/getdeviceptr teardown pattern used by owning clauses.
- Important symbols/configuration: key ops are `acc.declare_link`, `acc.declare_enter`, and function-scope `acc.declare_exit token(...)`; globals only get `acc.global_ctor`, and the file explicitly asserts absence of `acc.global_dtor`.
- Dependencies/integration: covers global, namespace, anonymous-namespace, and function-scope `extern` declarations, so it tests how semantic lookup feeds CIR `cir.get_global` before ACC wrapping.
- Risks/study notes: this is primarily a lifetime-policy test; the critical distinction versus `device_resident`/`present` is “enter only, no per-object delete,” so regressions would show up as extra cleanup IR or wrong symbol resolution for `extern` references.
