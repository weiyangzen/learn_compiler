# Research: sources/llvm-project/llvm/lib/Target/ARM/AsmParser/CMakeLists.txt

Source group: `group-006487-7f976e9719ce`
Grouped report: `Docs/researches/groups/group-006487-7f976e9719ce_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/CMakeLists.txt`
Purpose: builds the `LLVMARMAsmParser` component from `ARMAsmParser.cpp`, wiring the ARM assembly parser into LLVM’s componentized target build.

Important configuration:
- `add_llvm_component_library(LLVMARMAsmParser ...)` declares a reusable target-scoped library rather than a standalone executable.
- `LINK_COMPONENTS` pulls in ARM target description/info/utils plus generic MC parsing infrastructure: `MC`, `MCParser`, `CodeGenTypes`, `Support`, `TargetParser`.
- `ADD_TO_COMPONENT ARM` makes this library part of the top-level ARM target component.

Dependencies and integration role:
- Depends on ARM metadata layers (`ARMDesc`, `ARMInfo`, `ARMUtils`) and LLVM MC parser infrastructure, so it sits on the textual-assembly ingestion path, parallel to disassembly and codegen pieces.
- This file is minimal but important because wrong link dependencies here would surface as unresolved TableGen-generated matcher/writer/parser symbols at build or registration time.

Risks and study notes:
- Build coupling is implicit: parser implementation likely consumes generated matcher data from the target’s TableGen pipeline configured in the parent `ARM/CMakeLists.txt`.
- Good entry point for understanding ARM textual assembly support, but it contains only wiring, not behavior.
