# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/CMakeLists.txt

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/CMakeLists.txt`
- Purpose: TableGen build rules for OpenACC directive support.
- Build steps: sets `LLVM_TARGET_DEFINITIONS` to `ACC.td`, generates `ACC.h.inc` via `--gen-directive-decl`, generates `ACC.inc` via `--gen-directive-impl`, and publishes target `acc_gen`.
- Integration role: connects the OpenACC TableGen schema to generated headers/implementation fragments consumed elsewhere.
