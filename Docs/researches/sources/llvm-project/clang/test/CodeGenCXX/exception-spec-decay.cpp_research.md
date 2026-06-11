# Research: sources/llvm-project/clang/test/CodeGenCXX/exception-spec-decay.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exception-spec-decay.cpp`

- Purpose: verifies old-style dynamic exception specifications decay array types to pointer types in EH metadata.
- Important symbols/config: `foo() throw(Array)`, `S::foo() throw(S[10])`, templated `S2<T>::foo() throw(T)`.
- Dependencies/integration: checks emitted `landingpad` filter typeinfos (`_ZTIPi`, `_ZTIP1S`) under pre-C++11 exception-spec rules.
- Risks/study notes: legacy feature coverage only; useful when reading historical EH lowering, not modern noexcept-based behavior.
