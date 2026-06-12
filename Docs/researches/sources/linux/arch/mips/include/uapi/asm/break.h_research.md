# Research: sources/linux/arch/mips/include/uapi/asm/break.h

## Purpose
Defines the architectural break-code assignments used for user breakpoints, kprobes, uprobes, overflow traps, and related debug/event conditions. It is the shared trap-code namespace for software breakpoint users.

## Important APIs/Data Structures
Prominent macros/constants: `BRK_USERBP`, `BRK_SSTEPBP`, `BRK_OVERFLOW`, `BRK_DIVZERO`, `BRK_RANGE`, `BRK_BUG`, `BRK_UPROBE`, `BRK_UPROBE_XOL`, `BRK_MEMU`, `BRK_KPROBE_BP`, `BRK_KPROBE_SSTEPBP`, `BRK_MULOVF`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by ptrace, kprobes, uprobes, trap handlers, and debuggers that need to distinguish different software break reasons.

## Risks
Break-code reuse or mismatch causes instrumentation paths to steal each other’s traps.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
