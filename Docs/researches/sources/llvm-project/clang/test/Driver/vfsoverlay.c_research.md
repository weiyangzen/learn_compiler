# Research: sources/llvm-project/clang/test/Driver/vfsoverlay.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/vfsoverlay.c`
Tests that both `-ivfsoverlay` and `--vfsoverlay` are forwarded to the driver pipeline, and that nonexistent overlay files yield a clear diagnostic. Relevant to virtual filesystem integration used by indexing, modules, and SDK overlay setups.
