# Research: sources/llvm-project/flang/include/flang/Lower/LoweringOptions.h

## Purpose
`LoweringOptions.h` defines the typed option container controlling how front-end fragments are lowered to FIR/MLIR.

## Important APIs/Data Structures
- `LoweringOptionsBase` stores ordinary lowering options as public unsigned bitfields and enum options as protected unsigned bitfields.
- `LoweringOptions` adds typed getters/setters for enum-backed options via `LoweringOptions.def`.
- `getMathOptions` exposes mutable and const `MathOptionsBase`.

## Control Flow
There is little inline control flow: macro expansion creates storage and accessors. The constructor, defined elsewhere, is responsible for applying defaults from the option database.

## Dependencies
The header depends on `FPMaxminBehavior.h`, `MathOptionsBase.h`, and `LoweringOptions.def`.

## Integration Points
The lowering driver passes `LoweringOptions` into PFT creation and bridge/lowering phases. Option users read flags directly or through generated enum accessors to select lowering strategies.

## Risks
Ordinary options are public bitfields, so callers can bypass validation. Enum options are stored as unsigned bitfields, so invalid casts are possible if setters are not used carefully or bit widths are too narrow.

## Test/Build Signals
Build coverage should include macro expansion and constructor definition. Behavioral tests should verify defaults and option-sensitive lowering paths, especially math options and enum-backed FP max/min behavior.
