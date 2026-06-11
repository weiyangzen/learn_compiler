# Research: sources/llvm-project/llvm/cmake/config-ix.cmake

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/cmake/config-ix.cmake`
- Purpose: major LLVM configure-time probe script for headers, symbols, libraries, threading, compression/XML/HTTP/ICU/iconv support, host triple/native target selection, OCaml binding enablement, Python modules, linker tools, and platform-specific defines.
- Key configuration: sets `HAVE_*` feature variables, mutates `CMAKE_REQUIRED_*`, derives `LLVM_NATIVE_ARCH`, rewrites `LLVM_TARGETS_TO_BUILD` when `host`/`Native` are requested, and conditionally appends `ocaml` to `LLVM_BINDINGS`.
- Dependencies/integration: central input to generated config headers and to build graph decisions across LLVM; OCaml binding subtree above depends on its `FindOCaml`/`ctypes` logic and `LLVM_OCAML_INSTALL_PATH`.
- Risks/study notes: this file encodes a large amount of platform policy; small edits can silently change build capability detection or native-target selection across many components.
