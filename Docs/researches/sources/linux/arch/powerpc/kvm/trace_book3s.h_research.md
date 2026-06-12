# Research: sources/linux/arch/powerpc/kvm/trace_book3s.h

## Purpose
Supplies shared symbolic exit-code definitions used by both Book3S PR and Book3S HV trace headers.

## Important APIs/Data Structures
Its only substantive definition is `kvm_trace_symbol_exit`, a macro that maps Book3S trap/exit numbers to readable names like `DATA_STORAGE`, `SYSCALL`, `ALTIVEC`, and `VSX`.

## Control Flow
The header contains no runtime code. It is included by `trace_pr.h` and `trace_hv.h`, which embed the macro inside their tracepoint `__print_symbolic()` formatting.

## Dependencies
There are no heavy dependencies beyond the including trace headers and the PowerPC exit numbering they describe.

## Integration Points
Acts as a shared vocabulary layer so both PR and HV trace streams render exit causes consistently without duplicating the exit-name table in each header.

## Risks
If Book3S exit codes change and this table is not updated, trace output becomes misleading even though code still compiles. Because it is macro-only, consumers also depend on exact include discipline.

## Test/Build Signals
The main build signal is successful inclusion from `trace_pr.h` and `trace_hv.h`. Runtime validation is indirect: Book3S trace output should print symbolic exit names rather than raw numbers.
