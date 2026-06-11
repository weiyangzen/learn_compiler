# Research: sources/llvm-project/clang/test/Driver/darwin-builtin-modules.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-builtin-modules.c`
- Purpose: tests when Darwin adds `-fbuiltin-headers-in-system-modules`.
- Important config: “old” SDK/target combinations expect the flag; newer SDKs/platforms (including DriverKit and a fake modern SDK) must not emit it.
- Integration role: Darwin SDK-version-sensitive module/header policy test.
- Risks/study notes: this is version-gated behavior; SDK contents and target OS version jointly control emission.
