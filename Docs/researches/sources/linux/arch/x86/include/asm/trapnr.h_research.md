# Research: sources/linux/arch/x86/include/asm/trapnr.h

## Purpose
Collects the numeric IDs for x86 event types and exception/trap vectors so virtualization code, FRED support, and trap handling can share one symbolic numbering scheme.

## Important APIs/Data Structures
The file defines `EVENT_TYPE_*` constants for external interrupts, NMI, hardware exceptions, software interrupts, and other architected event classes. It also defines `X86_TRAP_*` numbers for the standard x86 exception vectors including `DE`, `DB`, `NMI`, `BP`, `UD`, `GP`, `PF`, `VE`, `CP`, `VC`, and `IRET`.

## Control Flow
This is a pure numbering header, but those numbers drive dispatch tables and exception decoding elsewhere. Virtualization entry logic, FRED event parsing, and generic trap handlers use them to decide which handler to run and which reporting path to take.

## Dependencies
There are no header dependencies. The values are tied to the x86 architectural vector layout and to event-type encodings used by FRED, Intel VT-x, and AMD SVM.

## Integration Points
Any code that needs stable trap numbers or event-type IDs can include this header instead of open-coding constants. It is especially relevant at boundaries between low-level entry code, virtualization support, and higher-level trap handling.

## Risks
The main risk is accidental divergence from architectural numbering or from firmware/virtualization encodings. Because these are raw numeric contracts, a single wrong define would send control flow into the wrong handler without any local type safety.

## Test/Build Signals
There is almost no build-time signal beyond successful inclusion. Runtime signal is indirect: correct trap dispatching, correct virtualization event decoding, and sane exception labeling in logs or ptrace-visible state.
