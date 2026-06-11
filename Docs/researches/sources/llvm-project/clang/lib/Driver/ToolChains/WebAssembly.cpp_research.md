# Research: sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.cpp`
- Purpose: implements the WebAssembly toolchain, linker selection, WASI/Emscripten policy, exception-feature coordination, sysroot include/lib layout, and optional post-link `wasm-opt`.
- Important symbols: `WebAssembly::getMultiarchTriple`, `GetCXXExceptionsDir`, `wasm::Linker::getLinkerPath`, `TargetBuildsComponents`, `WantsPthread`, `wasm::Linker::ConstructJob`, `AppendLibDirAndLTODir`, `addClangTargetOptions`, `addLibCxxIncludePaths`, `addLibStdCXXIncludePaths`.
- Dependencies: GNU/common driver helpers, VFS/path APIs, LLVM version string, PIC parsing, sanitizer/runtime helpers, external tools `wasm-ld`, `wasm-component-ld`, `wasm-opt`.
- Integration role: sets multiarch sysroot search, chooses `crt1-command.o` vs `crt1-reactor.o`, handles component-model targets (`wasip2+`), injects pthread/shared-memory semantics, enforces target-feature coupling for threads and Wasm EH, and supports either libc++ or libstdc++.
- Risks: many behaviors depend on target OS/environment naming; Wasm EH/SjLj option validation is complex and spread across normal flags and `-mllvm`; post-link `wasm-opt` mutates the final artifact conditionally.
- Study notes: this is the densest file in the subset; separate concerns into linker-path policy, sysroot layout, feature validation, and stdlib include/lib discovery.
