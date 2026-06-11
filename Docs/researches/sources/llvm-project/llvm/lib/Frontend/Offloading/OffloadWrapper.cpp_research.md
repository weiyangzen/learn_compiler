# Research: sources/llvm-project/llvm/lib/Frontend/Offloading/OffloadWrapper.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/Offloading/OffloadWrapper.cpp`
- Generates LLVM IR wrappers that embed offload binaries and register/unregister them with OpenMP, CUDA, HIP, and SYCL runtimes at startup/shutdown.
- OpenMP path builds `__tgt_device_image` / `__tgt_bin_desc` globals in `createBinDesc`, optionally parsing `OffloadBinary` headers to point at the embedded payload rather than wrapper bytes, then emits constructor/unregister helpers calling `__tgt_register_lib` / `__tgt_unregister_lib`.
- CUDA/HIP path builds fatbin sections and wrapper structs (`createFatbinDesc`), then emits constructor/destructor flows around `__cudaRegisterFatBinary` / HIP equivalents. `createRegisterGlobalsFunction` walks `__tgt_offload_entry` arrays and dispatches to kernel/global/managed/surface/texture registration libcalls based on entry kind, flags, and size.
- SYCL path is simpler: `SYCLWrapper` embeds a raw offload binary and registers/unregisters it via `__sycl_register_lib` / `__sycl_unregister_lib`, with ctor/dtor priorities of 1.
- Integration depends on IR construction, object/offload binary layout knowledge, target triples/sections, and runtime ABI names. Section naming differs across Mach-O vs ELF/COFF and CUDA vs HIP.
- Risks/study notes: this code is ABI- and platform-sensitive. Struct layouts, section names, ctor priorities, and runtime symbol spellings must match external runtimes exactly. The generated IR also assumes specific `__tgt_offload_entry` field ordering supplied by `offloading::getEntryTy(M)`.
