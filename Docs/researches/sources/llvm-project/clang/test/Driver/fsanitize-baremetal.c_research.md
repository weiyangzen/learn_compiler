# Research: sources/llvm-project/clang/test/Driver/fsanitize-baremetal.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-baremetal.c`
Checks which sanitizers are accepted on bare-metal ARM/AArch64 toolchains and which are rejected. Supported ones include `address`, `kernel-address`, `hwaddress`, `kernel-hwaddress`, `thread`, `vptr`, `safe-stack`, `undefined`, `scudo`, and `function`; unsupported examples are `memory`, `kernel-memory`, `leak`, `dataflow`, and `shadow-call-stack`, making this a target-capability gatekeeper.
