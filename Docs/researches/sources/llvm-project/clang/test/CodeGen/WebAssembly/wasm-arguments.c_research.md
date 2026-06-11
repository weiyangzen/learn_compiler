# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-arguments.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-arguments.c`
- Purpose/config: ABI-shape test for WebAssembly arguments/returns across `wasm32`, `wasm64`, and `-target-abi experimental-mv`. It covers primitive widths, struct/union passing, single-element aggregate coercion, sign/zero extension of small integers, enums, big enums, and bitfields.
- Integration/risks/study notes: Important symbols are `s1`, `s2`, `simple_union`, `bitfield1`, and the small wrapper functions whose signatures are checked. This is a dense ABI reference: standard ABI uses `byval`/`sret` for many aggregates, while experimental multivalue returns/passes them by value; risk is that many checks are signature-only and will churn if ABI rules or LLVM IR attributes change.
