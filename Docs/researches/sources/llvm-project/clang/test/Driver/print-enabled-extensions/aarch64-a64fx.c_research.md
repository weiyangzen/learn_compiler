# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-a64fx.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-a64fx.c`
Exact-output test for `--print-enabled-extensions -mcpu=a64fx`. It documents the printed feature table for Fujitsu A64FX, notably SVE plus Armv8.1/8.2-era features like LSE, PAN2, FCMA, and RAS; integration role is the user-facing extension-report schema. Risk is output brittleness because both whitespace and feature ordering are checked.
