# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryFunction.h

## Purpose
`BinaryFunction` is BOLT's low-level representation of a function or function fragment in a compiled binary. It tracks disassembled instructions, CFG basic blocks, layout, symbols, profile data, exception/unwind metadata, jump tables, relocations, constant islands, split fragments, and emission state.

## Important APIs/Data Structures
The `State` enum describes lifecycle stages: `Empty`, `Disassembled`, `CFG`, `CFG_Finalized`, `EmittedCFG`, and `Emitted`. Profile flags describe branch/basic/memory-event profile kinds. Supporting structures include `IndirectCallProfile`, `IndirectCallSiteProfile`, `CallSite`, `IslandInfo`, CFI instruction vectors, LSDA tables, relocation maps, jump table maps, and `BasicBlockListType`.

Key APIs cover block iteration, disassembly (`disassemble`), CFG construction (`buildCFG`), post-processing, branch fixing, loop/dominator analysis, profile management, exception handling, hash computation, emitted-size estimates, symbol/name lookup, split-fragment management, constant island management, jump table access, address translation, and final emission state transitions.

## Control Flow
A function starts in `Empty`, receives symbols/relocations and raw address/size metadata, then `disassemble` populates offset-indexed instructions, labels, branches, CFIs, and jump-table hints. `buildCFG` turns disassembled instructions into `BinaryBasicBlock` nodes with successor/predecessor edges. Optimization and analysis operate in CFG state using block/layout APIs. Finalization fixes branches and CFI, updates exception ranges, computes sizes, emits code, and then `setEmitted` can release CFG-heavy memory while preserving address mapping information.

## Dependencies
The header depends on many BOLT core headers: `BinaryBasicBlock`, `BinaryContext`, `BinaryDomTree`, `BinaryLoop`, `BinarySection`, `DebugData`, `FunctionLayout`, `JumpTable`, `MCPlus`, and `NameResolver`. LLVM dependencies include DWARF, MC symbols/instructions/context, object files, ADT containers, iterator utilities, and `RWMutex`.

## Integration Points
`BinaryContext` constructs functions and is a friend for creation and symbol mapping. `BinaryBasicBlock` objects are exclusively managed by `BinaryFunction`. `BinaryLoopInfo` and `BinaryDominatorTree` hang off the function for CFG analysis. Function layout and fragments drive emission. Relocations, jump tables, constant islands, DWARF units, and LSDA metadata connect the function to binary-wide rewrite state.

## Risks
State preconditions are strict: several APIs assert that relocations are only accessed in `Empty`, instructions before CFG are accessed only when CFG is unavailable, and CFG operations require CFG state. Function fragments, cold blocks, landing pads, and constant islands create complex cross-function dependencies. MC emitters and context access can require locking for thread safety. Incorrect branch/CFI repair can produce invalid code or unwind data.

## Test/Build Signals
Important signals include successful disassembly, CFG validation, branch validation, jump-table post-processing, loop/dominator construction, profile post-processing, exception LSDA parsing/updating, hash stability tests, emitted-size/address-translation tests, and end-to-end rewritten binary execution. Compile-time graph trait instantiation also validates integration with LLVM graph algorithms.
