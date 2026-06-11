# Research: sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/lit.local.cfg

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/lit.local.cfg`
Local lit configuration that injects `%clang-ssaf-analyzer-with-plugin`. It loads `SSAFExamplePlugin` from LLVM’s shared-library dir, providing the plugin-backed analyzer binary used by these tests.
