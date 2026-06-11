# Research: sources/llvm-project/clang/test/Driver/darwin-embedded.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-embedded.c`
- Purpose: tests Apple embedded/MachO ARM architecture handling, especially float ABI defaults and matching runtime library selection.
- Important config: various `-arch` (`armv6m`, `armv7m`, `armv7em`, `armv8m.*`, `armv8.1m.main`), `-fPIC`, `-mfloat-abi=*`, and expected runtime libraries `libclang_rt.soft_*` / `hard_*`.
- Integration role: links target CPU/ABI policy to compiler-rt multilib selection for embedded Apple targets.
- Risks/study notes: ABI and runtime library coupling is the central study point; “softfp links soft runtime” is explicitly encoded.
