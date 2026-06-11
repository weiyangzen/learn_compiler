# Research: sources/llvm-project/clang/test/OpenMP/target_update_count_expression_codegen.c

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_update_count_expression_codegen.c`
Purpose: verifies that count expressions on `target update` distinguish non-contiguous sections from contiguous ones in emitted mapping metadata. Key configuration is `-fopenmp-enable-irbuilder` plus checks on `.offload_sizes`, `.offload_maptypes`, `STRUCT_DESCRIPTOR_DIM`, and the two functions `test_non_contig_dimension_count` / `test_contig_byte_size`; dependencies are IRBuilder-based OpenMP lowering and `__tgt_target_data_update_mapper`. Integration role: guards a specific contract that NON_CONTIG mappings store dimension count in `offload_sizes`, while contiguous mappings store byte size. Main risk is silent semantic drift in mapper-flag encoding or descriptor construction after IRBuilder refactors.
