# Research: sources/llvm-project/llvm/cmake/modules/TableGen.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/TableGen.cmake`
Purpose: infrastructure for running LLVM TableGen-like generators and registering their outputs/host tools. Important symbols: `tablegen`, `add_public_tablegen_target`, `add_tablegen`; globals such as `LLVM_TARGET_DEFINITIONS`, `LLVM_TABLEGEN_FLAGS`, `TABLEGEN_OUTPUT`. Dependencies: `LLVMDistributionSupport`, CMake depfile support, generator policies (`CMP0116`), host/native tool handling, distribution install logic. Integration role: nearly every generated `.inc` in LLVM flows through here; it also emits `tablegen_compile_commands.yml` for `tblgen-lsp-server`. Risks: behavior differs by generator/CMake version, especially Ninja depfiles on Windows; host-tool vs cross-tool logic is subtle; extra outputs for `-gen-register-info` must stay in sync with tblgen behavior. Study notes: the important split is `tablegen()` for per-output custom commands vs `add_tablegen()` for defining/installing the tblgen executable itself.
