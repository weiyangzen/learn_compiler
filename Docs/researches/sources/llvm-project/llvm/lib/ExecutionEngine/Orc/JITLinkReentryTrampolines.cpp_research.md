# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITLinkReentryTrampolines.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITLinkReentryTrampolines.cpp`
Generates JITLink graphs containing anonymous reentry trampolines that jump to `__orc_rt_reenter`, and scrapes their finalized addresses back out via an `ObjectLinkingLayer` plugin. `Create` selects an emission function for `aarch64` or `x86_64`, `emit` creates a named graph plus an exported side-effect symbol to force emission, and `TrampolineAddrScraperPlugin` records anonymous symbol addrs from the reentry section during `PreFixupPasses`. Integration role is the trampoline source for `LazyReexportsManager`; main risk is explicit architectural limitation and reliance on anonymous-symbol enumeration ordering inside the reentry section.
