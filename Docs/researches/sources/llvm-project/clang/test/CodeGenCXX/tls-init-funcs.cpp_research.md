# Research: sources/llvm-project/clang/test/CodeGenCXX/tls-init-funcs.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/tls-init-funcs.cpp`
Tests emission of TLS wrappers and init functions for plain TLS globals, TLS variable templates, inline TLS locals, and external TLS references on Darwin and MinGW. `@_ZTW...` wrappers, `cxx_fast_tlscc`, and `_tlv_atexit` are the key integration points. Risk areas are wrapper linkage/comdat rules and platform-specific TLS calling conventions.
