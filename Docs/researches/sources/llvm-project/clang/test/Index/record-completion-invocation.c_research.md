# Research: sources/llvm-project/clang/test/Index/record-completion-invocation.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/record-completion-invocation.c`
Purpose: ensure libclang emits a structured invocation record when code completion crashes or fails, including operation type, tool args, completion location, and unsaved-file hashes. The file itself is just a harness for remapped completion input.

Important symbols/configuration: `CINDEXTEST_INVOCATION_EMISSION_PATH`, `-code-completion-at=%s:10:1`, `-remap-file=...record-parsing-invocation-remap.c`, optional `LIBCLANG_DISABLE_CRASH_RECOVERY=1`, and JSON `CHECK`. Dependencies are libclang crash/failure logging infrastructure and unsaved-file hashing. Risk is environment/path sensitivity, but regexes keep it manageable.

Study notes: unlike parse logging, this test expects `"libclang.operation":"complete"` and an `"invocation-args"` array.
