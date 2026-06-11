# Research: sources/llvm-project/clang/test/Driver/emulated-tls.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/emulated-tls.cpp`
Purpose: tests target-default and explicit `-f[no-]emulated-tls` forwarding plus LTO plugin propagation. Important targets are Android, Cygwin, OpenBSD defaults, and Linux/OpenBSD LTO. Role: TLS model selection contract across compile and link. Risk: target defaults and plugin option emission can diverge.
