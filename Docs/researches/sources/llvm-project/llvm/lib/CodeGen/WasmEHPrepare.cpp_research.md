# Research: sources/llvm-project/llvm/lib/CodeGen/WasmEHPrepare.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/WasmEHPrepare.cpp`
- Purpose: rewrites LLVM EH IR into the WebAssembly EH model expected by wasm codegen, especially around catchpads and direct post-unwind personality calls.
- Key symbols: `WasmEHPrepareImpl`, `prepareThrows`, `prepareEHPads`, `prepareEHPad`; uses globals/intrinsics such as `__wasm_lpad_context`, `llvm.wasm.throw`, `llvm.wasm.catch`, `llvm.wasm.landingpad.index`, `llvm.wasm.lsda`, `llvm.wasm.get.exception`, `llvm.wasm.get.ehselector`.
- Important mechanics: replaces code after `llvm.wasm.throw` with `unreachable` and deletes newly dead successors; for catchpads, replaces `wasm.get.exception` with `wasm.catch`, optionally stores landing-pad index and LSDA into `__wasm_lpad_context`, calls `_Unwind_CallPersonality`, then replaces `wasm.get.ehselector` with a load from the context global.
- Dependencies/integration: depends on wasm intrinsics, runtime-libcall naming for `_Unwind_CallPersonality`, EH personality classification, and IR CFG utilities; expects the scoped wasm personality (`__gxx_wasm_personality_v0`-style) and uses funclet bundles on the personality wrapper call.
- Risks/study notes: this pass assumes a very specific IR shape emitted by clang for wasm EH; it mutates TLS global state and relies on later lowering/selection to interpret `wasm.catch` and landingpad-index intrinsics correctly; single `catch (...)` pads intentionally skip personality/selector handling, which is a useful control-flow split to keep in mind while reading.
