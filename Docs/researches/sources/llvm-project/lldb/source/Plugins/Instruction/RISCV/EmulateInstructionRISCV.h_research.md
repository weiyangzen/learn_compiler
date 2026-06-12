# Research: sources/llvm-project/lldb/source/Plugins/Instruction/RISCV/EmulateInstructionRISCV.h

## Purpose
This header declares LLDB's RISC-V instruction emulator and a RISC-V-specific single-step breakpoint predictor.

## Important APIs/data structures
`EmulateInstructionRISCV` derives from `EmulateInstruction` and stores the last `DecodeResult` plus the last decoded size. Public methods cover plugin creation/lifecycle, architecture support, instruction read/evaluate/set, decode/execute helpers, memory templates, register info, and floating-point status helpers. `RISCVSingleStepBreakpointLocationsPredictor` derives from `SingleStepBreakpointLocationsPredictor` and identifies LR/SC sequences.

## Control flow
LLDB creates the emulator for RISC-V architectures. The emulator reads or sets an opcode, decodes it into `m_decoded`, executes it through implementation visitor logic, and reports the last instruction size for breakpoint sizing. The predictor inspects decoded instructions around PC before choosing breakpoint addresses.

## Dependencies
The header depends on `RISCVInstructions.h`, LLDB emulation/logging/register APIs, option values, and LLVM `Error`. It exposes templated `ReadMem`/`WriteMem` wrappers over the base emulation memory APIs.

## Integration points
The class supports any, PC-modifying, and prologue/epilogue emulation. Its `GetSingleStepBreakpointLocationsPredictorCreator` installs the RISC-V predictor into LLDB's single-step flow. `GetLastInstrSize` helps the predictor and breakpoint sizing code distinguish compressed and non-compressed instructions.

## Risks
The header exposes decode and execute helpers publicly, which is convenient for tests/predictors but increases coupling to `DecodeResult`. The memory templates use unsigned reads/writes and are suitable for scalar integral operations, not arbitrary memory side effects.

## Test/build signals
Compilation verifies base-class override compatibility and template use. Behavioral signals include plugin creation for RISC-V triples, 16-bit and 32-bit instruction size tracking, and correct LR/SC breakpoint prediction.
