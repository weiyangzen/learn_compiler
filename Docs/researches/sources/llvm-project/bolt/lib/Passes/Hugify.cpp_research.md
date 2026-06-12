# Research: sources/llvm-project/bolt/lib/Passes/Hugify.cpp

## Purpose
`Hugify.cpp` implements `HugePage`, a small pass that injects a trampoline entry function used by BOLT runtime huge-page support. It redirects the program start through generated code when the binary/runtime context supports it.

## Important APIs/Data Structures
- `HugePage::runOnFunctions(BinaryContext &BC)` is the pass entry point.
- `BinaryContext::getRuntimeLibrary`, `isELF`, and `StartFunctionAddress` gate applicability.
- `createInjectedBinaryFunction` creates the trampoline function.
- `MCPlusBuilder::createSymbolTrampoline` emits target instructions to reach the original start symbol.
- `BinaryFunction` and `BinaryBasicBlock` APIs build and finalize a one-block injected function.

## Control Flow
The pass exits unless a runtime library exists, the binary is ELF, and the start function address is known. It finds the `BinaryFunction` at the start address, creates a basic block containing a symbol trampoline to the start symbol, inserts it into a new injected function named `__bolt_hugify_start_program`, marks that function finalized, and applies a BTI fixup if the context uses BTI.

## Dependencies
The file depends on BOLT injected-function support, target trampoline creation in `MCPlusBuilder`, ELF/runtime availability from `BinaryContext`, and optional BTI support.

## Integration Points
The injected function becomes part of `BC.getInjectedBinaryFunctions()` and is later appended to output functions by population/emission passes. It integrates with runtime huge-page setup and start-symbol handling.

## Risks
- The pass asserts that the entry-point function exists when the start address is set.
- It only handles ELF binaries with BOLT runtime support.
- Correctness depends on the target trampoline and BTI fixup implementation.
- The helper creates a finalized CFG directly, so later passes must accept injected finalized functions.

## Test/Build Signals
Tests should cover no-op gating without runtime/ELF/start address, injected function creation, trampoline target correctness, CFI state and invalid offset setup, output-function inclusion, and BTI fixup behavior. Build coverage is through `LLVMBOLTPasses`.
