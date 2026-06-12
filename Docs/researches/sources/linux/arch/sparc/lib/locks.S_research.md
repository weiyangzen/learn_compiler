# Research: sources/linux/arch/sparc/lib/locks.S

## Purpose
Low-level SPARC reader-writer lock primitives that spin on the embedded write-lock byte and update the shared counter directly.

## Important APIs/Data Structures
- Visible entry points: `___rw_read_enter`, `___rw_read_exit`, `___rw_read_try`, and `___rw_write_enter` plus several internal spin helpers.
- Important data layout: the code treats the lock word and the byte at `[%g1 + 3]` as separate pieces of state.

## Control Flow
The entry routines first check the write-lock byte. If it is busy they branch into local spin helpers that repeatedly sample or `ldstub` the byte until it clears, then retry the main operation. Successful read enter/exit paths increment or decrement the shared count, while write enter waits until the non-byte portion indicates no active readers.

## Dependencies
Dependencies are `linux/export.h`, `asm/ptrace.h`, `asm/psr.h`, `asm/smp.h`, `asm/spinlock.h`, plus the lock layout defined by the SPARC spinlock headers. Build-visible context: `lib-$(CONFIG_SPARC32) += copy_user.o locks.o`

## Integration Points
These symbols are the architecture-specific slow path for rwlock operations on older SPARC code paths that still use the out-of-line helpers.

## Risks
The implementation is tightly coupled to lock memory layout and to the side effects of `ldstub`. It is also clearly contention-sensitive because the spin loops are open-coded.

## Test/Build Signals
The source is 98 lines long and exposes 4 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
