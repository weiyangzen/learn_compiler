# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsLazy/OrcV2CBindingsLazy.c

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsLazy/OrcV2CBindingsLazy.c`
Purpose: demonstrates lazy reexports in ORCv2 C API by defining `foo_body` / `bar_body`, reexporting them as `foo` / `bar`, and having `entry(argc)` call one path conditionally.
Important symbols/configuration: embedded IR strings `FooMod`, `BarMod`, `MainMod`; `parseExampleModule`; `LLVMOrcCreateLocalIndirectStubsManager`; `LLVMOrcCreateLocalLazyCallThroughManager`; `LLVMOrcLazyReexports`; exported/callable `LLVMJITSymbolFlags`.
Dependencies: IRReader C API for `LLVMParseIRInContext2`; LLJIT lazy-call-through and stubs manager support.
Integration role: shows symbol-level laziness layered over eagerly-added modules.
Risks: `parseExampleModule` uses `LLVMParseIRInContext2` with an `ErrMsg` out-arg, which does not match the usual modern signature and suggests API/version fragility; no explicit release for mangled interned symbol entries in `ReExports`; label `cleanup :` is unusual but valid C.
Study notes: the `_body` naming convention is central; it avoids collisions between implementation symbols and lazily reexported public entrypoints.
