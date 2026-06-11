# Research: sources/llvm-project/clang/tools/clang-linker-wrapper/LinkerWrapperOpts.td

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-linker-wrapper/LinkerWrapperOpts.td`
Purpose: TableGen source for `clang-linker-wrapper` CLI and internal device-link arguments. Important configuration: wrapper-only flags (`--linker-path`, `--cuda-path`, `--device-linker`, `--device-compiler`, `--emit-fatbin-only`, `--override-image`, `--wrapper-jobs`, time-trace controls) are separated from device-only synthetic flags (`--arch`, `--triple`, `--whole-program`, `--linker-arg`, `--compiler-arg`). Dependencies: `llvm/Option/OptParser.td`; generates `LinkerWrapperOpts.inc` consumed by the C++ wrapper. Integration role: defines the user-visible control surface plus hidden plumbing used when the wrapper synthesizes per-device invocations. Risks/study notes: a few aliases for `library` point to `library_path`, which is worth verifying in generated behavior; Windows-style `out:`/`libpath:` options are supported for host-link compatibility.
