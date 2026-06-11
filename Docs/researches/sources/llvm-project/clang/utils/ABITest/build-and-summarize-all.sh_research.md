# Research: sources/llvm-project/clang/utils/ABITest/build-and-summarize-all.sh

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/build-and-summarize-all.sh`
Purpose: convenience driver to build and summarize ABI failures for both 32/64-bit and both test families.
Important configuration: loops over `return-types` and `single-args` directories for `32` and `64`, invoking `build-and-summarize.sh`.
Integration role: top-level batch runner across ABITest matrix directories.
Study notes/risk: assumes the four subdirectories exist and share a uniform script interface.
