# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/thunk-mangling.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/thunk-mangling.cpp`
Purpose: confirms that virtual thunk mangling reflects the relative-vtable slot width. The expected thunk name uses `n12` rather than `n24` because slots are `i32`-based, so the encoded offset shrinks from three pointer-widths to 12 bytes. This is binary-compatibility-sensitive name generation; risk is link failures if thunk symbols retain absolute-layout offsets.
