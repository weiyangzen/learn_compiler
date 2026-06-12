# Research: sources/linux/arch/arm64/include/asm/linkage.h

## Purpose
Overrides the generic arm64 assembly linkage macros so exported assembly functions automatically start with a BTI landing pad and obey the configured function alignment.

## Important APIs/Data Structures
Important macros are `__ALIGN`, `__ALIGN_STR`, and the overridden `SYM_FUNC_START*` and `SYM_TYPED_FUNC_START` forms, each of which expands to a symbol prologue followed by `bti c`.

## Control Flow
The control flow is macro expansion only. Any assembly file using these linkage helpers gets a standardized alignment directive and a Branch Target Identification landing instruction inserted at function entry, regardless of visibility or typed/weak/noalign flavor.

## Dependencies
Depends on `asm/assembler.h` in assembly context and on the generic symbol macros that `SYM_START` and `SYM_TYPED_START` provide.

## Integration Points
Integrated by arm64 assembly sources across the kernel so BTI hardening is consistently applied to entry points that conform to the procedure call standard.

## Risks
Because this overrides fundamental linkage macros, drift from generic definitions can affect every assembly function in the architecture. Missing or misplaced BTI instructions can break hardening or, on BTI-enforcing systems, cause control-flow faults.

## Test/Build Signals
Signals are successful assembly builds with BTI-enabled configs and correct disassembly showing `bti c` at relevant symbol starts.
