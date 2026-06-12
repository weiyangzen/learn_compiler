# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexExpectProgramState.py

## Purpose
This command describes an expected partial or complete program state and checks whether the collected debugger trace reaches it.

## Important APIs/Data Structures
Helpers `frame_from_dict` and `state_from_dict` convert dictionaries into `StackFrame`, `SourceLocation`, and `ProgramState` objects. `DexExpectProgramState` stores the original text, `expected_program_state`, `times`, and `encounters`.

## Control Flow
The constructor converts the single positional state dictionary into a `ProgramState`. `get_watches()` walks expected frames and emits `StepExpectInfo` entries for any watched expressions, using explicit frame locations or falling back to the command path. `eval(step_collection)` scans every collected step, records matching step indices, and succeeds if the match count satisfies `times`.

## Dependencies
It imports `chain`, `CommandBase`, `StepExpectInfo`, and several `dex.dextIR` classes. `chain` is imported but not used in the active code.

## Integration Points
Debugger adapters populate `ProgramState` in `StepIR`. This command feeds expected watches to controllers before execution and later uses `ProgramState.match` to score observed execution.

## Risks
The command mutates input dictionaries by replacing nested dicts with IR objects. It assumes expected state dictionaries conform to `dextIR` constructors. Match strictness depends on `ProgramState.match`, outside this file.

## Test/Build Signals
Signals include watches being requested for expected frame expressions and `encounters` containing step indices after evaluation. Failures show up as unmet `times` constraints.
