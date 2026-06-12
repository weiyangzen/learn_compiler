# Research: sources/llvm-project/bolt/lib/Passes/DataflowAnalysis.cpp

## Purpose
`DataflowAnalysis.cpp` provides shared helper functions and debug printers for BOLT data-flow analyses. It defines predecessor/successor program-point traversal and register-state formatting used by analysis passes.

## Important APIs/Data Structures
- `operator<<(raw_ostream &, const BitVector &)` prints compact debug representations of bit-vector states.
- `doForAllPreds(const BinaryBasicBlock &, std::function<void(ProgramPoint)>)` visits predecessor program points and landing-pad throw sites.
- `doForAllSuccs(const BinaryBasicBlock &, std::function<void(ProgramPoint)>)` visits successor entry points.
- `RegStatePrinter::print` formats bit-vector register states using `MCRegisterInfo` names.
- `ProgramPoint` abstracts positions at instructions or block boundaries.

## Control Flow
The predecessor helper visits valid CFG predecessors at their last program point. For landing pads, it also scans thrower blocks for invoke instructions whose EH info targets the landing pad and calls the callback at the invoke instruction. The successor helper visits valid successors at their first program point. Printers choose between explicit set-bit output and inverted "all except" output for dense states.

## Dependencies
The file depends on `BinaryBasicBlock`, `BinaryFunction`, `BinaryContext::MIB`, EH annotations from `MCPlusBuilder`, LLVM `BitVector`, and `MCRegisterInfo`.

## Integration Points
These helpers are reused by forward/backward data-flow frameworks where exceptional control flow must be represented in addition to normal CFG edges. The register-state printer supports debug output for register analyses and liveness-like passes.

## Risks
- EH predecessor handling requires accurate `isInvoke` and `getEHInfo` annotations.
- Invalid blocks are skipped, so analyses must ensure validity state is up to date.
- The generic `BitVector` stream operator emits detailed contents only under `LLVM_DEBUG`; non-debug output is intentionally terse.

## Test/Build Signals
Tests should exercise normal predecessor/successor traversal, landing-pad thrower traversal, invalid block filtering, and debug dumps for sparse and dense bit vectors. Build coverage is through `LLVMBOLTPasses`.
