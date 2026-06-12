# Research: sources/linux/arch/powerpc/kernel/misc.S

## Purpose
Collects small cross-architecture PowerPC assembly helpers that are needed very early or too low-level for C, namely relocation-offset discovery, `setjmp`/`longjmp`, and stack-frame inspection.

## Important APIs/Data Structures
The public symbols are `reloc_offset`, `add_reloc_offset`, `setjmp`, `longjmp`, and `current_stack_frame`. The `setjmp`/`longjmp` pair use a caller-supplied save area whose layout differs slightly between PPC32 and PPC64 because PPC64 saves individual callee-saved registers while PPC32 uses `stmw/lmw`.

## Control Flow
`reloc_offset` is implemented as a trivial entry into `add_reloc_offset`, which uses a link-register self-reference and an embedded literal to compute the runtime-minus-link-time delta. `setjmp` stores LR, stack pointer, TOC, CR, and preserved registers into the save area and returns zero. `longjmp` restores the saved machine state, resumes the saved LR, and returns the supplied nonzero value or coerces zero to one. `current_stack_frame` simply returns the caller frame pointer from the current stack.

## Dependencies
Depends on PowerPC assembler compatibility macros, ABI-sized load/store helpers, exported-symbol support, and architecture offset definitions. It deliberately avoids higher-level kernel services because these routines must be usable in low-level contexts.

## Integration Points
These helpers are linked into generic kernel subsystems that need non-local control transfer or relocation math during early boot and exception-oriented paths. The relocation helpers are also marked as non-probeable, which keeps kprobes away from fragile low-level assembly.

## Risks
The save-area layout is implicit and ABI-sensitive; any consumer that assumes the wrong register layout will corrupt returns on `longjmp`. The relocation helper also relies on exact code generation around the local literal label, so edits that disturb that convention can break early relocation logic.

## Test/Build Signals
Build signals are unconditional for PowerPC assembly support, with PPC32/PPC64 branching inside the implementation. Runtime signals are indirect: successful early relocation, correct non-local returns, and sane stack unwinding in low-level users. Failures usually manifest as immediate control-flow corruption rather than clean diagnostics.
