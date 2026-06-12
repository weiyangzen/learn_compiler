# Research: sources/libunwind/src/loongarch64/siglongjmp.S

## Purpose
- This file exists to provide assembly continuation labels used by longjmp/siglongjmp based resume paths.
- It encodes low-level calling convention and context layout details that the C unwinder cannot express portably.

## Important APIs/Data Structures
- Exported labels: `_UI_siglongjmp_cont`, `_UI_longjmp_cont`.

## Control Flow
- Assembly entry labels: `_UI_siglongjmp_cont`, `_UI_longjmp_cont`.
- Runtime control flow is straight-line register save/restore plus the ISA return instruction; there is no higher-level branching in this file.

## Dependencies
- Dependencies are primarily structural: neighboring backend code relies on the declarations or constants defined here.

## Integration Points
- Exported assembler symbols such as `_UI_siglongjmp_cont`, `_UI_longjmp_cont` are consumed by the C backend or jump/context flows.

## Risks
- The source carries an explicit maintenance warning: `Dummy implementation for now.`.
- The assembly path bypasses compiler type checking and saves/restores only the registers encoded here, so omitted registers or ABI mismatches are hard to detect.

## Test/Build Signals
- Build signal: assembler acceptance is the primary check; the emitted symbols must match the C side expectations exactly.
- Negative signal: comments indicate intentionally incomplete coverage, so a clean build does not imply fully implemented runtime behavior.

