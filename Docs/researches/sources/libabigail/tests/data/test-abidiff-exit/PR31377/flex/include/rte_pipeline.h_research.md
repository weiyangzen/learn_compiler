# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31377/flex/include/rte_pipeline.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31377/flex/include/rte_pipeline.h`
DPDK pipeline public header snapshot used in an ABI diff exit test; it declares opaque `rte_pipeline`, table/port stats structs, action enums, handler typedefs, and the full pipeline management API. Key visible ABI detail is `struct rte_pipeline_table_entry` ending with C99 flexible array member `uint8_t action_data[]`. Integration role: “flex” side of a header-only comparison; risk is that changing FAM spelling can affect source compatibility and debug-type rendering even if layout is unchanged.
