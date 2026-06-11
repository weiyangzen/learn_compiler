# Research: sources/llvm-project/clang/test/CodeGenCXX/sret_cast_with_nonzero_alloca_as.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sret_cast_with_nonzero_alloca_as.cpp`
AMDGPU ABI test for an `sret` result in nonzero alloca address space (`addrspace(5)`), verifying Clang inserts the necessary `addrspacecast` before byte-wise writes into the returned aggregate. The risk is mishandling mixed address spaces when doing manual `char*`/`reinterpret_cast<char*>` stores into the sret object.
