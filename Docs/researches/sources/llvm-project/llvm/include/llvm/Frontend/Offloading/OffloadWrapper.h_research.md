# Research: sources/llvm-project/llvm/include/llvm/Frontend/Offloading/OffloadWrapper.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/OffloadWrapper.h`
- Purpose: declares IR-wrapping helpers that embed device binaries/images into a host `Module` and emit runtime registration glue.
- Main APIs: `wrapOpenMPBinaries`, `wrapCudaBinary`, `wrapHIPBinary`, `wrapSYCLBinaries`.
- Shared configuration: `EntryArrayTy` is a pair of globals for `__start`/`__stop` offload-entry arrays; wrappers accept optional suffixes and mode-specific flags like `Relocatable` or `EmitSurfacesAndTextures`.
- SYCL-specific config: `SYCLJITOptions` carries compile and link options for runtime JIT scenarios.
- Dependencies: LLVM IR `Module`, `ArrayRef`, `Error`.
- Integration role: this is the frontend/offloading bridge from raw bundled images to host-side runtime-visible globals and constructors.
- Study notes: comments distinguish OpenMP multi-image input from CUDA/HIP single-fatbinary input; emitted runtime registration details are out-of-line.
