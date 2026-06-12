# Research: sources/llvm-project/bolt/lib/RuntimeLibs/HugifyRuntimeLibrary.cpp

## Purpose

`HugifyRuntimeLibrary.cpp` implements the BOLT runtime-library adapter for automatic hugify support. It adjusts command-line state so BOLT emits hot text in a layout compatible with huge-page promotion, loads the hugify runtime archive, and records the runtime entry symbol used later by rewrite-time hook logic.

## Important APIs and Data Structures

- `HugifyRuntimeLibrary::adjustCommandLineOptions(const BinaryContext &BC) const` validates incompatible options and prepares global option state.
- `HugifyRuntimeLibrary::link(BinaryContext &BC, StringRef ToolPath, BOLTLinker &Linker, BOLTLinker::SectionsMapper MapSections)` resolves and loads the hugify runtime archive, then finds `__bolt_hugify_self`.
- `opts::RuntimeHugifyLib` is the hidden/user-facing path option for the archive, defaulting to `libbolt_rt_hugify.a`.
- `opts::HotText` is forced on because automated hugify depends on hot-text layout support.
- `RuntimeStartAddress` is populated from the linked runtime symbol and later consumed by `RewriteInstance` runtime-hook paths.

## Control Flow

`adjustCommandLineOptions()` first rejects simultaneous manual `-hot-text` and automatic `-hugify`, because manual precompiled hugify support and automatic runtime insertion are mutually exclusive. It then enables `opts::HotText`, since the hugify flow requires hot text section handling. Finally, it verifies that `BC.StartFunctionAddress` is known, because the runtime needs an input-binary entry point.

`link()` computes the archive path with `getLibPath(ToolPath, opts::RuntimeHugifyLib)`, loads it into the provided `BOLTLinker` with the section mapper callback, asserts that only one runtime start address is in use, looks up `__bolt_hugify_self`, and stores that symbol's linked address as `RuntimeStartAddress`. Missing symbol definitions are fatal.

## Dependencies

The implementation depends on `HugifyRuntimeLibrary.h`, `BinaryContext`, `BOLTLinker`, LLVM command-line support, and runtime-library base helpers such as `getLibPath`, `loadLibrary`, and symbol lookup through `BOLTLinker`.

It is compiled into `LLVMBOLTRuntimeLibs` by `RuntimeLibs/CMakeLists.txt` and selected by `RewriteInstance.cpp` when `opts::Hugify` is active.

## Integration Points

- `RewriteInstance` installs `HugifyRuntimeLibrary` on `BinaryContext` when the hugify option is set.
- `RewriteInstance::adjustCommandLineOptions()` calls this adapter before later hot-text defaults are applied, so setting `opts::HotText` affects section movement and layout.
- `RewriteInstance::emitAndLink()` calls `link()`, after BOLT's own emitted object is loaded, and maps new runtime sections through `mapAllocatableSections`.
- `RewriteInstance` uses `RuntimeStartAddress` to hook runtime initialization through the configured runtime-library hook mechanism, including entry point or init-array/dynamic-entry updates.
- `RewriteInstance::discoverStorage()` and `mapCodeSections()` contain hugify-specific extra page alignment for non-fixed-load-address binaries.

## Risks

- The code exits immediately on invalid option combinations or missing entry/symbol data, so command-line validation failures are not recoverable by callers.
- It assumes the archive defines `__bolt_hugify_self`; packaging or build changes to the runtime archive can silently compile but fail at rewrite time.
- The implementation asserts against multiple runtime libraries, matching the current broader limitation that only one runtime start address is supported.
- Forcing `opts::HotText` mutates global option state; ordering with other option adjustments in `RewriteInstance` matters.
- Huge-page layout depends not only on this file but also on rewrite layout paths that add alignment padding for hugify.

## Test and Build Signals

- Build signal: this file must compile as part of `LLVMBOLTRuntimeLibs` and link against BOLT core/linker utilities.
- Positive runtime signals include successful `-hugify` rewrites that load `libbolt_rt_hugify.a`, resolve `__bolt_hugify_self`, and produce a hooked runtime start address.
- Negative runtime signals include explicit `BOLT-ERROR` messages for combining manual `-hot-text` with `-hugify`, missing entry point, or missing `__bolt_hugify_self` in the runtime archive.
- Functional tests should exercise default archive lookup, explicit `-runtime-hugify-lib`, PIE/non-fixed-load alignment behavior, and conflict handling with manual hot-text support.
