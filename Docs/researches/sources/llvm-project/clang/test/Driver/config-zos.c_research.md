# Research: sources/llvm-project/clang/test/Driver/config-zos.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/config-zos.c`
- Purpose: tests z/OS default config discovery from an `etc/clang.cfg` adjacent layout.
- Important config: symlinked `clang`, target `s390x-ibm-zos`, `CLANG_NO_DEFAULT_CONFIG` unset, and `--no-default-config` opt-out.
- Integration role: platform-specific default config search policy test.
- Risk/study note: path layout is the contract under test; confirms opt-out fully suppresses injected defines.
