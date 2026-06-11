# Research: sources/llvm-project/clang/test/CodeGenCXX/inalloca-vector.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inalloca-vector.cpp`
- Purpose: tests `inalloca` interoperability with vector arguments under MS ABI register-passing rules.
- Important symbols/config: `NonTrivial`, `__m128`, `receive_vec_128`, `pass_vec_128`, `fastcall_receive_vec`, `vectorcall_receive_vec`.
- Dependencies/integration: i686 Win32; checks which vectors remain in registers and which are passed indirectly via pointers stored in the inalloca pack.
- Risks/study notes: highly ABI-specific; valuable for studying mixed register/inalloca argument partitioning.
