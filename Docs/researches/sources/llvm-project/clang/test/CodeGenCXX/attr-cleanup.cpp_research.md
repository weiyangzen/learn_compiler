# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-cleanup.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cleanup.cpp`
- Purpose: confirms `__attribute__((cleanup))` works in C++ namespace-qualified form and emits a destructor-like cleanup call at scope exit.
- Important symbols/config: local `void *fp __attribute__((cleanup(N::free)));` in `main` should generate a call to `_ZN1N4freeEPv`.
- Dependencies/integration: covers cleanup attribute handling in the C++ front end, name lookup for `N::free`, and scope-exit emission.
- Risks: minimal test surface; it checks only call presence, not exact lifetime ordering. Useful as a smoke test for C cleanup semantics surviving C++ name mangling.
