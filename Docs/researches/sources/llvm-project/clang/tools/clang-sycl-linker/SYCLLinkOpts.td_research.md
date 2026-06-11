# Research: sources/llvm-project/clang/tools/clang-sycl-linker/SYCLLinkOpts.td

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/clang-sycl-linker/SYCLLinkOpts.td`
Purpose: declarative option definition source for `clang-sycl-linker`, used to generate `SYCLLinkOpts.inc` consumed by the C++ tool.

Important symbols/configuration: defines standard help/version/output flags plus linker-specific options such as `--library-path=`, `--device-libs=`, `--arch=`, `--triple=`, `--save-temps`, `--dry-run`, `--print-linked-module`, Intel AOT passthrough flags, and `--module-split-mode=`. `LinkerOnlyOption` is a custom option flag used to classify internal-only options.

Dependencies/integration: relies on LLVM TableGen option infrastructure via `llvm/Option/OptParser.td`. This file is the authoritative CLI schema for the linker and drives both parsing IDs and help text.

Risks/study notes: option surface advertises SPIR-V dumping, but implementation support should be verified against the C++ file. `module-split-mode` defaults are documented here and must stay aligned with `runSYCLLink`.
