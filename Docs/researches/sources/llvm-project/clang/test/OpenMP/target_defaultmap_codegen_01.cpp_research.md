# Research: sources/llvm-project/clang/test/OpenMP/target_defaultmap_codegen_01.cpp

Source group: `group-005921-146bd242c290`
Grouped report: `Docs/researches/groups/group-005921-146bd242c290_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_defaultmap_codegen_01.cpp`
- Purpose: large host-codegen regression suite for `#pragma omp target defaultmap(...)` on many variable categories and OpenMP versions. It checks how implicit mappings are lowered into offload metadata and kernel signatures, especially for scalars, aggregates, pointers, VLAs, structs, `is_device_ptr`, `declare target`, and `declare target link`.
- Important configuration: `CK1`..`CK26` gate individual scenarios; `OMP6` enables the OpenMP 6.0 `storage` alias; `powerpc64le` and `i386` runs distinguish 64-bit value-passing from 32-bit by-reference lowering; `-fopenmp-simd` runs assert no `__kmpc`/`__tgt` emission.
- Important symbols/checks: repeated validation of `@.__omp_offloading...region_id`, `[[SIZES]]`, `[[TYPES]]`, `__tgt_target_kernel`, and outlined kernel prototypes. Map-type constants are the core oracle: e.g. `544` implicit alloc-like target param, `545/546/547` for `to`/`from`/`tofrom`, `800` literal/private-val cases, `673` 32-bit fallback-by-reference, `531` link/pointer-and-object cases.
- Dependencies: relies on Clang driver/test harness (`%clang_cc1`, PCH include flow) and LLVM `FileCheck`; semantically tied to OpenMP runtime ABI entrypoints and Clang’s map-type encoding.
- Integration role: this file is a broad ABI-facing contract for defaultmap lowering. Any change in Sema classification, CodeGen map construction, target ABI packing, or OpenMP version handling will show up here.
- Risks/study notes: the main subtlety is architecture-sensitive lowering for scalars whose bitwidth exceeds pointer width on 32-bit targets, plus version-sensitive keywords (`alloc` vs `storage`, `default`, `present`, `private`). The file also mixes semantic category selection with IR ABI checks, so failures may originate far from the visible pragma.
