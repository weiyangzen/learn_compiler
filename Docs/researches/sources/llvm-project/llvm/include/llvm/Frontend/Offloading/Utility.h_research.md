# Research: sources/llvm-project/llvm/include/llvm/Frontend/Offloading/Utility.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/Utility.h`
- Purpose: central utility header for offloading entry records, section emission, image containerization, and some target-specific helpers.
- Core runtime ABI: `EntryTy` describes one offloading registration record; `OffloadEntryKindFlag` encodes CUDA/HIP global/kernel/surface/texture/extern/constant metadata.
- Host IR helpers: `getEntryTy`, `getOffloadEntrySection`, `emitOffloadingEntry`, `getOffloadingEntryInitializer`, `getOffloadEntryArray`.
- AMDGPU utilities: compatibility test `isImageCompatibleWithEnv`, metadata struct `AMDGPUKernelMetaData`, and ELF metadata extraction `getAMDGPUMetaDataFromImage`.
- Containerization: `containerizeImage` wraps raw images into `OffloadBinary`; Intel helper `containerizeOpenMPSPIRVImage` specializes this for OpenMP SPIR-V.
- SYCL symbol table: packed binary format is documented by `SymbolTableHeader`/`SymbolTableEntry`, with `writeSymbolTable` and template `forEachSymbol`.
- Dependencies: LLVM IR, offload-binary object support, memory buffers, triples, `MapVector`, `StringMap`, `Error`.
- Risks/study notes: `EntryTy` carries explicit versioning and reserved bytes for runtime compatibility; SYCL symbol parsing uses raw `reinterpret_cast` over serialized blobs, so buffer integrity assumptions are important.
