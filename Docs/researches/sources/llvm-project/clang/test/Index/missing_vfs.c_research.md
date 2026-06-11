# Research: sources/llvm-project/clang/test/Index/missing_vfs.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/missing_vfs.c`
VFS-overlay error-handling test. The run passes a nonexistent overlay with `-ivfsoverlay %t/does-not-exist.yaml`, expects a fatal stderr diagnostic, and still checks stdout contains the local `foo` declaration. Integration is split-channel behavior under configuration failure.
