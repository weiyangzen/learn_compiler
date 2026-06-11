# Research: sources/llvm-project/llvm/lib/IRReader/CMakeLists.txt

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/IRReader/CMakeLists.txt`
- Purpose: declares `LLVMIRReader`, built from `IRReader.cpp`.
- Key config: installs headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/IRReader`; depends on `intrinsics_gen`.
- Dependencies: links `AsmParser`, `BitReader`, `Core`, and `Support`, reflecting the text-IR/bitcode split in the implementation.
- Integration/study notes: this is the front door for loading LLVM IR from files/buffers in both C++ and C APIs.
