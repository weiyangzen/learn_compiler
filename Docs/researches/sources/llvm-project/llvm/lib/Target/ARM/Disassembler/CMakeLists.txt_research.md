# Research: sources/llvm-project/llvm/lib/Target/ARM/Disassembler/CMakeLists.txt

Source group: `group-006487-7f976e9719ce`
Grouped report: `Docs/researches/groups/group-006487-7f976e9719ce_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Disassembler/CMakeLists.txt`
Purpose: builds the `LLVMARMDisassembler` component from `ARMDisassembler.cpp`.

Important configuration:
- Uses `add_llvm_component_library(LLVMARMDisassembler ...)`.
- Links ARM target metadata libraries plus disassembly-centric MC infrastructure: `ARMDesc`, `ARMInfo`, `ARMUtils`, `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`.
- `ADD_TO_COMPONENT ARM` attaches it to the ARM target component.

Dependencies and integration role:
- This is the build counterpart to `ARMDisassembler.cpp`; `MCDisassembler` is the key extra dependency compared with the asm parser target.
- It packages the runtime decoder and target registration entrypoint so LLVM tools like objdump-style disassemblers can resolve ARM machine code.

Risks and study notes:
- Link dependencies imply that disassembly depends not just on MC tables but also on ARM utility/info layers and codegen type metadata.
- Like the parser CMake file, behavior is not here, but missing/wrong link components would break generated decode-table consumers or registration.
