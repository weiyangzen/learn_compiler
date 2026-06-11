# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-dtor-union-narrowed.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-dtor-union-narrowed.cpp`
- Purpose: checks destructor emission when a global’s storage is narrowed to an anonymous union-containing subrecord type.
- Important symbols: `S::Rep`, union `shortbuf/longrep`, global `g`.
- Dependencies/integration: CIR must `bitcast` the narrowed global pointer back to `!rec_S` before calling `S::~S`; LLVM/OGCG parity is checked through global/init/dtor registration.
- Risks/study notes: this covers an easy-to-miss type-mismatch bug in destructor regions when constant initialization narrows storage layout.
