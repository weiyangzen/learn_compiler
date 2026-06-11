# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-inalloca.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-inalloca.cpp`
- Purpose: validates MV dispatch for by-value C++ objects on ABIs with different parameter passing, especially 32-bit MSVC `inalloca`.
- Important symbols/config: `bar(Foo o)` has default/sse4.2/ivybridge variants; `usage()` calls the resolver with a by-value `Foo`. Windows i686 uses `ptr inalloca(<{ %struct.Foo }>)`, Win64 uses a `dead_on_return` pointer, while Linux/Darwin explicitly must not mention `inalloca`.
- Dependencies/integration: combines target MV with ABI-lowered object passing and `musttail` forwarding from resolver to clone.
- Risks: subtle ABI breakage test; resolver signatures must exactly match clone signatures for `musttail`. Good study file for why MV dispatch has to mirror the lowered ABI, not the source signature.
