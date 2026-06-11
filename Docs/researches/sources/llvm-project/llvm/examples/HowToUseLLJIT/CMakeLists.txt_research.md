# Research: sources/llvm-project/llvm/examples/HowToUseLLJIT/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/HowToUseLLJIT/CMakeLists.txt`
Purpose: build definition for the ORC/LLJIT tutorial example. Important configuration: links `Core`, `OrcJIT`, `Support`, `nativecodegen`, and enables `EXPORT_SYMBOLS`. Dependencies: ORC JIT stack. Integration role: modern counterpart to the legacy JIT example. Risks: exported-symbol requirement matters for runtime symbol resolution on some platforms. Study notes: much smaller link surface than MCJIT examples.
