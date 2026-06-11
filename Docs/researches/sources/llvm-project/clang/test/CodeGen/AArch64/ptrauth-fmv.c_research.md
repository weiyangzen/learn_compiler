# Research: sources/llvm-project/clang/test/CodeGen/AArch64/ptrauth-fmv.c

Source group: `group-005112-0d716d295c1b`
Grouped report: `Docs/researches/groups/group-005112-0d716d295c1b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/ptrauth-fmv.c`
- Purpose: verifies that function multi-versioning clones and generated resolvers preserve pointer-authentication and branch-target-enforcement attributes.
- Important symbols/configuration: run lines cover both GNU-style flags (`-mbranch-target-enforce`, `-msign-return-address=all`) and Clang pointer-auth flags (`-fptrauth-calls`, `-fptrauth-returns`, `-fptrauth-auth-traps`) on both Linux AArch64 and Apple arm64 iOS triples.
- Important symbols: `target_clones("crc", "default")`, paired `target_version("crc")` / `target_version("default")`, emitted resolver symbols like `global_target_clones.resolver`, and pointer-return helpers `get_ptr1/get_ptr2` that force static symbol emission.
- Dependencies/integration role: checks frontend/codegen metadata propagation on FMV-generated functions, not runtime behavior. It specifically ensures both the clone bodies and their resolvers carry the expected IR attributes.
- Risks: this is naming- and attribute-string-sensitive. Any FMV symbol naming tweak or attribute spelling change will fail the test even if behavior is still correct.
- Study notes: concise reference for how Clang materializes FMV functions in IR: clone-specific suffixed entry points plus a resolver, with separate visibility for global vs `static` cases.
