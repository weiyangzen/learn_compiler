# Research: sources/llvm-project/clang/test/CIR/CodeGen/attr-noundef.cpp

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-noundef.cpp`
Purpose: checks where `noundef` should and should not appear for C++ ABI-lowered parameters/returns across structs, unions, `this`, vectors, exotic pointer kinds, `nullptr_t`, and `_BitInt`.

- Configuration: C++ mode on `x86_64-gnu-linux`; compares CIR presence plus LLVM/OGCG ABI details.
- Important symbols: namespaces `check_structs`, `check_unions`, `check_this`, `check_vecs`, `check_exotic`; types `Trivial`, `NoCopy`, `Huge`, vector `i32x3`, member-pointer typedefs, and `_BitInt(3)/(127)`.
- Dependencies/integration: mostly ABI/lowering validation rather than CIR op semantics; OGCG checks are often the strongest because they show exact lowered signatures, including `sret`, `signext`, split large `_BitInt`, and `this` pointer attributes.
- Key behaviors: trivial small aggregates return/pass directly; non-trivial or large aggregates use indirect ABI paths; `this` must be `noundef nonnull align dereferenceable`; vectors are `noundef`; array/function pointers are `noundef`; member pointers and `nullptr_t` are not; small `_BitInt` gets scalar `noundef`, large `_BitInt` follows target ABI lowering.
- Risks: target-specific ABI expectations are hard-coded to x86_64 and can drift with ABI/lowering changes; CIR checks are relatively shallow compared with LLVM/OGCG checks.
- Study notes: the file is mainly a catalog of exceptions to naive “all scalars are noundef” reasoning.
