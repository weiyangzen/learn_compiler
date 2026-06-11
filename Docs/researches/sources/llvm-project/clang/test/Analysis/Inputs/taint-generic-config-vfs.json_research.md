# Research: sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-vfs.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-vfs.json`
VFS overlay used to feed taint config via virtual filesystem. It maps `DIR/taint-generic-config-virtual.yaml` to external contents `DIR/taint-generic-config.yaml` using clang’s JSON VFS format. This tests config discovery through VFS rather than filesystem paths.
