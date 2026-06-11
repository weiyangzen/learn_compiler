# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main.c`
- Purpose/config: Confirms that the no-argument `main(void)` form stays unmangled for WebAssembly. The single check is `define i32 @main()`.
- Integration/risks/study notes: Serves as the counterpart to the argc/argv tests and isolates the frontend special-case for `main`. Very small surface area, so any naming rule changes here will be immediately obvious.
