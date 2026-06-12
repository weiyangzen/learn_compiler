# Research: sources/llvm-project/lld/wasm/Config.h

## Purpose
This header defines the global WebAssembly linker configuration and context state used by the lld wasm driver and writer pipeline. It maps command-line options into `Config`, groups input files and synthetic objects in `Ctx`, and names linker-synthesized wasm symbols in `Ctx::WasmSym`.

## Important APIs/Data Structures
- Enums: `UnresolvedPolicy` values `ReportError, Warn, Ignore, ImportDynamic`; `BuildIdKind` values `None, Fast, Sha1, Hexstring, Uuid`.
- `Config` contains option/state fields such as `allowMultipleDefinition`, `bsymbolic`, `checkFeatures`, `compressRelocations`, `demangle`, `disableVerify`, `emitRelocs`, `exportAll`, `exportDynamic`, `exportTable`, `extendedConst`, `growableTable`, `gcSections`, `keepSections`, `memoryImport`, `memoryExport`, `sharedMemory`, `importTable`, `importUndefined`, `is64`, `mergeDataSegments`, `noinhibitExec`, `pie`, `printGcSections` and more.
- `Ctx` owns input-file vectors, synthetic vectors, and `WasmSym` pointers including `globalBase`, `stackPointer`, `stackLow`, `stackHigh`, `tlsBase`, `tlsSize`, `tlsAlign`, `rodataStart`, `rodataEnd`, `dataEnd`, `heapBase`, `heapEnd`, `firstPageEnd`, `initMemoryFlag`, `initMemory`, `callCtors`, `callDtors`, `applyGlobalRelocs` and more.
- `errorOrWarn(const llvm::Twine &msg)` centralizes policy-sensitive diagnostic emission.

## Control Flow
- The driver initializes `ctx.arg` from command-line options, populates input-file vectors, and writer/relocation code reads these fields to decide layout and emitted sections.
- `Ctx::reset()` and the constructor provide lifecycle boundaries so the linker can run repeatedly as a library or under lit.
- Synthetic symbol pointers are filled as linker-generated globals/functions/data symbols are created, then reused by relocation, start-function, TLS, stack, heap, and table logic.

## Dependencies
- Includes LLVM ADT/support types, WebAssembly binary-format declarations, and cache pruning policy support.
- Forward declarations avoid pulling in full wasm linker class definitions while still exposing pointer-typed shared state.

## Integration Points
- This is a central integration surface for the wasm driver, symbol table, writer, relocation processing, LTO, and synthetic section code.
- Many listed wasm tests assert behavior controlled by these fields, including PIC/PIE/shared/TLS/feature/strip/unresolved-symbol options.

## Risks
- Adding configuration fields without disciplined initialization can leave stale state across repeated `lldMain` calls.
- Global mutable context makes option interactions subtle; fields such as `shared`, `pie`, `relocatable`, `is64`, `sharedMemory`, and `isPic` must remain mutually consistent.
- Synthetic symbol pointer names are de facto contracts with assembly tests and runtime ABIs.

## Test/Build Signals
- Build signal is successful compilation of the `lldWasm` target.
- Behavioral signals come from wasm LIT tests that exercise the options and synthesized symbols declared here.
