# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTInfo.h

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTInfo.h`
Purpose: macro-generated field table for parsing and printing `amd_kernel_code_t` / `AMDGPUMCKernelCodeT` structures, including raw fields, code-property bits, and compute program resource register subfields.

- This header is not a normal API header; it is an include-time table definition controlled by macros like `RECORD`, `PRINTFIELD`, `FIELD`, `CODEPROP`, `COMPPGM1`, and `COMPPGM2`.
- It maps user-facing textual names to structure members and subfields. Examples include raw kernel-code header fields (`kernel_code_entry_byte_offset`), `code_properties` bits (`enable_wavefront_size32`, `is_xnack_enabled`), and packed `compute_pgm_resource_registers` slices (`compute_pgm_rsrc1_vgprs`, `compute_pgm_rsrc2_user_sgpr`, `lds_size`, trap/workgroup-id enables).
- `PRINTCOMP` and `PARSECOMP` generate lambdas that read/write subfields through `G_00B848_*` / `S_00B848_*` and `G_00B84C_*` / `S_00B84C_*` accessor macros, masking and shifting into the 64-bit `compute_pgm_resource_registers`.
- Integration role: this table underpins assembler/disassembler-style printing and parsing of kernel descriptor fields without duplicating the field list in multiple places.
- Risks: because behavior is macro-driven, include context matters. Misdefining `RECORD`/support macros or changing field order/names can silently affect all generated parsers/printers. The TODO comments also show incomplete semantic decomposition for some packed fields like float mode and exception bits.
- Study notes: read it as data, not control flow. The bottom “table” region is the important part; the macro prelude just defines how each row expands in different inclusion contexts.
