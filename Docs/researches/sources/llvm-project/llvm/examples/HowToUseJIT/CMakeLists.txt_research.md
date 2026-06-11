# Research: sources/llvm-project/llvm/examples/HowToUseJIT/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/HowToUseJIT/CMakeLists.txt`
Purpose: build definition for the legacy ExecutionEngine tutorial example. Important configuration: links `Core`, `ExecutionEngine`, `Interpreter`, `MC`, `MCJIT`, `Support`, `nativecodegen`; uses `add_llvm_example`. Dependencies: legacy JIT components. Integration role: packages the “older JIT APIs” tutorial source. Risks: intentionally demonstrates APIs that the source itself marks as superseded by LLJIT. Study notes: compare with `HowToUseLLJIT` for API evolution.
