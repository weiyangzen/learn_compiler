# Research: sources/llvm-project/clang/lib/Headers/amdhsa_abi.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amdhsa_abi.h`
- Purpose: encodes the AMDHSA implicit kernel-argument layout for ABI version 5 as a C struct.
- Symbols/configuration: defines `amdhsa_implicit_kernarg_v5` with exact field order, 8-byte alignment, OpenCL global pointers, and fixed reserved regions; fields include launch geometry, global offsets, runtime buffers, queue pointer, and legacy `private_base/shared_base`.
- Dependencies/integration: depends only on `<stddef.h>` and `<stdint.h>`; this is an ABI contract header meant for codegen/runtime interop, not algorithmic use.
- Risks/study notes: the `_Static_assert`s are the core value here, pinning total size to 256 bytes and every published offset; any layout drift would be a hard ABI break.
