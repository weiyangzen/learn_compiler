# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-speculative-load-hardening.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-speculative-load-hardening.cpp`
- Purpose: checks function-level `speculative_load_hardening` and `no_speculative_load_hardening` attributes override default command-line settings consistently.
- Important symbols/config: `test1`/`test2` are positive forms, `test3`/`test4` negative forms, tested both with no flag, `-mspeculative-load-hardening`, and `-mno-speculative-load-hardening`.
- Dependencies/integration: function attributes in emitted LLVM IR are the contract; both GNU and C++11 attribute spellings are covered.
- Risks: only presence/absence of the IR attribute is checked, not actual hardened codegen. Good compact precedence test between per-function and TU-wide options.
