# Research: sources/llvm-project/clang/test/Driver/crel.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crel.c`
- Purpose: tests experimental CREL assembler/linker flag handling.
- Important config: `-Wa,--crel`, required companion `--allow-experimental-crel`, negation via `--no-crel`, target restrictions, IAS vs external assembler behavior, and LTO lowering to `-plugin-opt=-crel`.
- Integration role: ABI/tooling-relevant control over experimental relocation encoding.
- Risks/study notes: notable rule is that the allow-experimental gate is enforced for IAS but exempt for `-fno-integrated-as` and LTO forwarding.
