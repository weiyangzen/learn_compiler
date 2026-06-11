# Research: sources/llvm-project/clang/test/Layout/ms_struct-bitfields.c

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms_struct-bitfields.c`
Purpose: tests `#pragma ms_struct on` behavior for union bit-fields on a non-Windows target (`armv7-apple-darwin`), focusing on union size/alignment and zero-width fields. `union A`/`B` verify that aligned bit-fields do not raise union alignment here, while `union C`/`D` check how zero-width fields affect otherwise empty unions. Integration role: this isolates MS-struct bit-field semantics from the target ABI defaults; risk is accidentally applying normal target union rules instead of MS-struct packing.
