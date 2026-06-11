# Research: sources/llvm-project/clang/test/Driver/linker-wrapper.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linker-wrapper.c`
Purpose: comprehensive dry-run matrix for `clang-linker-wrapper` device-link orchestration across OpenMP/CUDA/HIP/SYCL, archives, overrides, parallel jobs, relocatable links, compression, target IDs, linker-arg forwarding, and error handling. Important symbols are the expected subcommands (`clang`, `fatbinary`, `clang-offload-bundler`, `llvm-objcopy`), image naming conventions, and wrapper options like `--device-linker`, `--offload-opt`, `--clang-backend`, and `--override=image=*`; integration role is the central executable-level contract for heterogeneous linking. Study note: this file is the best high-level map of wrapper behavior, but many assertions are order/path sensitive.
