# Research: sources/linux/arch/alpha/lib/stacktrace.c

## Purpose
Reconstructs Alpha call chains by scanning instruction streams and stack frames instead of relying on frame pointers or DWARF unwind data.

## Important APIs/Data Structures
- Macros/constants such as `MAJOR_OP`, `LDA_OP`, `STQ_OP`, and `BR_OP`: they shape the implementation details or calling contract.

## Control Flow
`stacktrace()` prints the current frame, uses `display_stored_regs()` to decode callee-saved register stores in the prologue, advances the stack pointer by the amount discovered through `stack_increment()`, and then searches backward for the next prologue with `seek_prologue()`. The loop stops when the recovered return PC no longer points into kernel text.

## Dependencies
- Header dependencies: `linux/kernel.h`.

## Integration Points
This is a debugging aid for Alpha-specific crash analysis. Its instruction-decode macros embody assumptions about Alpha prologue code generation rather than consuming generic unwind metadata.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- The file tends to trade readability for low-level efficiency, so future modifications need careful review against the original architectural assumptions.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/kernel.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
