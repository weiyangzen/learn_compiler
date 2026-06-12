# Research: sources/llvm-project/bolt/include/bolt/Passes/PointerAuthCFIFixup.h

## Purpose
Declares the pointer-auth CFI fixup pass. It fills missing return-address state annotations on newly inserted instructions and covers function-fragment boundaries that need explicit state transitions.

## Important APIs/Data Structures
`PointerAuthCFIFixup` is a `BinaryFunctionPass` with `runOnFunctions()` and `runOnFunction()`. Private helpers infer unknown states, fill individual basic blocks or all-new stub blocks, query first known state, mark blocks, and cover fragment starts.

## Control Flow
For each function, the pass copies known RA state across unknown instructions, handles signing/authenticating instructions, fills all-unknown stubs from prior layout state, and inserts or marks state changes at split function fragment starts.

## Dependencies
Depends on `BinaryPasses.h`, MC annotations that store RA state, `BinaryContext` instruction helpers, and `FunctionFragment` layout information.

## Integration Points
Runs after transformations that insert instructions or split functions on pointer-auth platforms. It repairs metadata needed for correct CFI emission and pointer-auth state tracking.

## Risks
The header notes new instructions lack state annotations. Copying state from the wrong previous instruction or fragment can make CFI incorrect, especially after splitting where adjacent layout blocks end up in different fragments.

## Test/Build Signals
Signals include no unknown RA-state annotations after fixup, correct `OpNegateRAState` or equivalent coverage at signed fragment starts, and valid CFI in emitted split functions.
