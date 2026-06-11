# Research: sources/llvm-project/llvm/lib/Frontend/OpenACC/CMakeLists.txt

Source group: `group-006341-544791d4ed17`
Grouped report: `Docs/researches/groups/group-006341-544791d4ed17_research.md`

## `sources/llvm-project/llvm/lib/Frontend/OpenACC/CMakeLists.txt`

- Purpose: defines the `LLVMFrontendOpenACC` component library.
- Important configuration:
  - Compiles only `ACC.cpp`.
  - Exposes additional header search dirs under `llvm/Frontend` and `llvm/Frontend/OpenACC`.
  - Declares `DEPENDS acc_gen`, confirming generated OpenACC sources are mandatory build inputs.
  - Links `LLVMSupport` and `LLVMFrontendDirective`.
- Dependencies/integration:
  - This is a small frontend library layered on common support plus directive-handling infrastructure.
  - No `LINK_COMPONENTS` block is used; direct `target_link_libraries` suggests a narrower dependency surface than OpenMP.
- Risks:
  - Build breaks will likely come from generation ordering (`acc_gen`) or missing generated headers, not from this file’s structure.
- Study notes:
  - The minimal source list reinforces that OpenACC support here is mostly generated/shared infrastructure rather than large handwritten code.
