# Research: sources/llvm-project/lld/tools/lld/lld.cpp

## Purpose
This file is the thin executable entry point for the monolithic `lld` binary. It dispatches command-line invocations to COFF, ELF, MinGW, Mach-O, or WebAssembly drivers and adds lit-test reexecution/crash-recovery behavior around `lldMain`.

## Important APIs/Data Structures
- `lld_main(int argc, char **argv, const llvm::ToolContext &)` is the generated-driver entry used by the LLVM tool driver.
- `unsafeLldMain(...)` is declared for the fast non-test path that bypasses crash recovery and memory cleanup.
- `inTestVerbosity()` reads `LLD_IN_TEST` and controls repeated invocations for lit determinism checks.
- Registered drivers via `LLD_HAS_DRIVER`: `coff`, `elf`, `mingw`, `macho`, `wasm`.

## Control Flow
- Enable ANSI diagnostics, honor `FORCE_LLD_DIAGNOSTICS_CRASH`, and wrap argv as `ArrayRef<const char *>`.
- Outside lit tests, call `unsafeLldMain(..., LLD_ALL_DRIVERS, exitEarly=true)` and return immediately.
- Inside lit tests, enable `CrashRecoveryContext`, run `lldMain` repeatedly, suppress intermediate output through `inTestOutputDisabled`, and fail if return codes differ.

## Dependencies
- Includes LLVM support headers and lld common driver/error/memory headers: `lld/Common/Driver.h`, `lld/Common/ErrorHandler.h`, `lld/Common/Memory.h`, `llvm/ADT/STLExtras.h`, `llvm/ADT/SmallVector.h`, `llvm/ADT/Twine.h`, `llvm/Support/CommandLine.h`, `llvm/Support/CrashRecoveryContext.h`, `llvm/Support/LLVMDriver.h`, `llvm/Support/Path.h`, `llvm/Support/PluginLoader.h`, `llvm/Support/Process.h`.
- Depends on generated driver registration macros and all linked lld driver libraries supplied by the adjacent CMake target.

## Integration Points
- This is the process-level bridge between installed `lld` executable names and target-specific driver implementations.
- The lit loop is an integration check for LLD-as-library cleanup because repeated runs must be possible and deterministic.

## Risks
- Changing dispatch or `argv[0]` flavor behavior can break symlinked tool names such as `ld.lld`, `lld-link`, and `wasm-ld`.
- The test-only repeat loop must keep output suppression and return-code comparison aligned or lit failures become noisy.

## Test/Build Signals
- Built by `sources/llvm-project/lld/tools/lld/CMakeLists.txt` as the `lld` tool.
- Runtime signals include `LLD_IN_TEST` and `FORCE_LLD_DIAGNOSTICS_CRASH`.
