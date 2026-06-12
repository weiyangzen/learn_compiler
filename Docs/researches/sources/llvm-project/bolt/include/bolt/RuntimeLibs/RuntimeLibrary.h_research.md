# Research: sources/llvm-project/bolt/include/bolt/RuntimeLibs/RuntimeLibrary.h

## Purpose

`RuntimeLibrary.h` defines the abstract base class for BOLT runtime-library integrations. It provides the common contract for option adjustment, data emission, static library linking, and runtime init/fini address reporting.

## Important APIs and Data Structures

- `RuntimeLibrary` has a virtual destructor and vtable anchor.
- `getRuntimeFiniAddress()` and `getRuntimeStartAddress()` expose addresses set by concrete runtimes.
- Pure virtual hooks are `addRuntimeLibSections()`, `adjustCommandLineOptions()`, `emitBinary()`, and `link()`.
- Protected state stores `RuntimeFiniAddress` and `RuntimeStartAddress`.
- Protected helpers resolve runtime library paths by tool path or install directory and load a static library through `BOLTLinker`.

## Control Flow

The rewrite pipeline selects a concrete runtime library, asks it to declare extra sections, adjusts command-line options, emits any required metadata/data through an `MCStreamer`, and links the runtime object/library. The concrete runtime records start/fini addresses so `RewriteInstance` can patch dynamic init/fini entries when needed.

## Dependencies

The header depends on `BOLTLinker`, `StringRef`, `MCStreamer`, `BinaryContext`, and standard vectors.

## Integration Points

`HugifyRuntimeLibrary` and `InstrumentationRuntimeLibrary` implement this interface. `RewriteInstance` uses the interface without depending on concrete runtime details, while `BOLTLinker` performs actual static-library loading.

## Risks

Runtime path resolution must handle build-tree and installed layouts. Start/fini addresses are ABI-sensitive; bad values can prevent runtime initialization or finalization. Concrete libraries must keep emitted section names and linked object symbols synchronized with the rewrite pipeline.

## Test and Build Signals

Build signals include successful subclass implementation and linkage. Behavioral signals include runtime library discovery, static object loading, correct runtime start/fini address patching, emitted runtime data matching the linked code, and successful execution of rewritten binaries using each runtime.
