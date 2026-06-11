# Research: sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.h`
- Purpose: declares the wasm linker tool and the WebAssembly toolchain overrides.
- Important symbols: `tools::wasm::Linker`, `toolchains::WebAssembly`.
- Dependencies: `ToolChain`, `Gnu.h`.
- Integration role: encodes wasm defaults such as compiler-rt, libc++ default, no PIC/PIE/profiling/blocks runtime, DWARF v4, and custom include/lib discovery hooks.
- Risks: many important methods are private overrides, so this target’s behavior is intentionally sealed behind driver dispatch.
- Study notes: header is a compact inventory of all wasm-specific policy knobs touched by the `.cpp`.
