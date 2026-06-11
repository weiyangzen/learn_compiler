# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes.c`
- Purpose: extensive z/OS mixed-pointer-size codegen test covering implicit/explicit casts, indexing through nested `__ptr32` pointer graphs, low-memory system-structure access, `sizeof`, function pointers, and scalar loads through converted pointers.
- Important symbols/config: `struct Foo` mixes `p32`, `p64`, `cp64`; `ptr32_to_ptr`, `ptr_to_ptr32`, and `ptr32_to_ptr32` check when `addrspacecast` is required or forbidden. `test_indexing*`, `test_misc*`, `get_processor_count`, `get_sizes_ptr32`, `host_cpu` validate real pointer arithmetic patterns and that `__ptr32` function pointers are 4 bytes.
- Dependencies/integration: deeply tied to LLVM address-space modeling (`ptr addrspace(1)`), `getelementptr` index width differences (`i32` for 31-bit memory paths vs `i64` for normal pointers), and optimizer simplification on z/OS.
- Risks/study notes: this is the highest-value mixed-pointer file because it encodes many semantics at once: cast insertion, pointer-size-dependent `sizeof`, and chained dereferences through PSA/CVT-like absolute addresses. The repeated constants and memory walks suggest ABI/runtime-structure assumptions that would break if `__ptr32` lowering changes.
