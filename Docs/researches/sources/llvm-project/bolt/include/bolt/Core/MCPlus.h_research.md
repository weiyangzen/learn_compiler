# Research: sources/llvm-project/bolt/include/bolt/Core/MCPlus.h

## Purpose
`MCPlus.h` declares the small core extension layer that lets BOLT attach metadata annotations to LLVM `MCInst` objects. It also defines the instruction list container type used throughout BOLT's MC-level transformations.

## Important APIs and Data Structures
`InstructionListType` is a `std::vector<MCInst>`, with a comment noting that `SmallVector` caused memory regression. In namespace `MCPlus`, `MCLandingPad` represents exception landing-pad/action metadata. `MCAnnotation::Kind` enumerates first-class annotation slots such as EH landing pad/action, GNU args size, jump table, tail call, conditional tail call, original offset, label, size, dynamic branch, return-address signing state, CFI state markers, and `kGeneric`.

`MCSimpleAnnotation<ValueType>` stores typed generic annotations. `isAnnotationSentinel`, `getNumPrimeOperands`, and `primeOperands` distinguish real instruction operands from annotation operands.

## Control Flow
BOLT appends a sentinel `MCOperand::kInst` with null instruction pointer to mark the start of annotation operands. Annotation payloads are stored as immediate operands after the sentinel and are interpreted by `MCPlusBuilder`. Consumers use prime operand helpers to analyze actual instruction operands without seeing BOLT metadata.

## Dependencies
The header depends on LLVM `MCExpr`, `MCInst`, iterator ranges through included LLVM support, and STL vectors.

## Integration Points
`MCPlusBuilder` implements most annotation creation, deletion, and interpretation APIs on top of this encoding. Passes and target-specific builders use annotations for EH, jump tables, tail calls, labels, sizes, dynamic branches, pointer-auth state, and generic pass-local state.

## Risks
The annotation encoding relies on a null `kInst` operand being distinguishable from legitimate target operands; the helper accounts for non-null instruction operands on VLIW-like architectures. Any analysis that iterates all operands instead of prime operands may accidentally treat metadata as assembly operands. Annotation lifetimes are managed by `MCPlusBuilder`, not by `MCInst` itself.

## Test and Build Signals
Signals include annotation round-trip tests, instruction printing/emission tests, and passes that strip or lower annotations. Build risks are low but changes to LLVM `MCOperand` representation or target use of `kInst` operands would be important.
