# Research: sources/libunwind/src/loongarch64/getcontext.S

## Purpose
- This file exists to capture a minimal machine context into the architecture `ucontext_t` layout expected by libunwind.
- It encodes low-level calling convention and context layout details that the C unwinder cannot express portably.

## Important APIs/Data Structures
- Exported labels: `_Uloongarch64_getcontext`.
- Layout/control macros: `SREG`, `SPC`.
- Direct includes: `"offsets.h"`, `<endian.h>`.

## Control Flow
- Assembly entry labels: `_Uloongarch64_getcontext`.
- Macro-expanded store or restore sequences encode the exact machine-context layout expected by the paired C backend.
- Runtime control flow is straight-line register save/restore plus the ISA return instruction; there is no higher-level branching in this file.

## Dependencies
- Compile-time dependencies come from `"offsets.h"`, `<endian.h>`.

## Integration Points
- Exported assembler symbols such as `_Uloongarch64_getcontext` are consumed by the C backend or jump/context flows.

## Risks
- Correctness depends on hard-coded ABI and OS layout assumptions; kernel or libc layout drift would break unwinding or context restore.
- The assembly path bypasses compiler type checking and saves/restores only the registers encoded here, so omitted registers or ABI mismatches are hard to detect.

## Test/Build Signals
- Build signal: assembler acceptance is the primary check; the emitted symbols must match the C side expectations exactly.

