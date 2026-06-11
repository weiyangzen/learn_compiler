# Research: sources/llvm-project/clang/tools/clang-nvlink-wrapper/ClangNVLinkWrapper.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-nvlink-wrapper/ClangNVLinkWrapper.cpp`
Purpose: wraps NVIDIA `nvlink` to add archive extraction, symbol resolution, LTO, PTX assembly via `ptxas`, and input normalization that `nvlink` itself lacks. Important symbols: `getInput` performs archive/member extraction and lazy symbol resolution; `createLTO` builds an `lto::LTO` configured for NVPTX assembly output; `runPTXAs` converts PTX to cubin; `runNVLink` forwards sanitized args to `nvlink`; `hasFatBinary` distinguishes host fat objects from device objects. Dependencies: LLVM LTO, archive/object readers, external `ptxas` and `nvlink`, and generated options from `NVLinkOpts.inc`. Integration role: offload-device linker specifically for NVIDIA, sitting below Clang driver/offload flows where uniform linker semantics are needed. Risks/study notes: file-type support is narrow (`bitcode`, ELF relocatable, archive); lazy archive extraction logic is custom and correctness-sensitive; dry-run changes `hasFatBinary` behavior when `--assume-device-object` is set.
