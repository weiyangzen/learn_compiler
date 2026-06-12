# Research: sources/llvm-project/bolt/include/bolt/RuntimeLibs/HugifyRuntimeLibrary.h

## Purpose

`HugifyRuntimeLibrary.h` declares the runtime-library integration used for BOLT's hugify mode. It adjusts options and links support code needed to request or manage huge-page behavior for rewritten binaries.

## Important APIs and Data Structures

- `HugifyRuntimeLibrary` derives from `RuntimeLibrary`.
- `addRuntimeLibSections()` is a final no-op, indicating this runtime does not advertise extra custom section names through that hook.
- `adjustCommandLineOptions(const BinaryContext &BC)` validates or modifies options for hugify mode.
- `emitBinary()` is a final no-op for this runtime.
- `link(BinaryContext &, StringRef ToolPath, BOLTLinker &, SectionsMapper)` links runtime code.

## Control Flow

When hugify support is enabled, the rewrite pipeline asks the runtime library to adjust options, emit any required binary data, and link its static support object/library. This implementation performs work in `adjustCommandLineOptions()` and `link()`, while section-list and binary-emission hooks are empty.

## Dependencies

The header depends on `RuntimeLibrary`, `BinaryContext`, `MCStreamer`, `StringRef`, and `BOLTLinker`.

## Integration Points

The class participates in the runtime-library stage of `RewriteInstance`, sharing the `RuntimeLibrary` contract with instrumentation. It uses the common linker interface to add support code into the output binary.

## Risks

Because custom-section and emission hooks are empty, any required data must be provided by the linked runtime object or option adjustments. Linker path resolution depends on `ToolPath` and installed runtime library layout. Incorrect option adjustment can produce a binary whose huge-page assumptions do not match generated code/data layout.

## Test and Build Signals

Build signals include successful compilation and linkage of the hugify runtime implementation. Behavioral signals include hugify mode selecting valid options, runtime library resolution through `ToolPath` or installation paths, successful linking, and rewritten binaries executing with expected huge-page support behavior.
