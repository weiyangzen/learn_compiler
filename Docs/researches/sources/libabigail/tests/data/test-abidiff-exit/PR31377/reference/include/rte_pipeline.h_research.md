# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31377/reference/include/rte_pipeline.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31377/reference/include/rte_pipeline.h`
Reference snapshot of the same DPDK API, with the notable difference that `action_data` is spelled as GNU zero-length array `__extension__ uint8_t action_data[0]`. Everything else in the visible ABI is effectively identical. Study note: this pair is a precise source-level regression test for FAM-vs-zero-length-array treatment.
