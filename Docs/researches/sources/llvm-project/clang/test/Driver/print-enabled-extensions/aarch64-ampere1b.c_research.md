# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-ampere1b.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-ampere1b.c`
Print contract for `-mcpu=ampere1b`. Compared with `ampere1a`, the visible differentiators are CSSC, HCX, WFxT, and XS; risk is straightforward feature-list churn as LLVM’s CPU model evolves.
