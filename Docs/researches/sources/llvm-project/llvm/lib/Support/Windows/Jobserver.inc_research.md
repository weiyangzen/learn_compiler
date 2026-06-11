# Research: sources/llvm-project/llvm/lib/Support/Windows/Jobserver.inc

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/Jobserver.inc`
- Purpose: Windows GNU-make jobserver client implemented with a named semaphore.
- Important symbols/config: `JobserverClientImpl` opens the semaphore from `JobserverConfig::Path`; `tryAcquire` returns one implicit slot first, then non-blocking semaphore tokens; `release` restores either the implicit slot flag or one semaphore count.
- Dependencies/integration/risks/study notes: uses Win32 semaphore APIs plus an atomic `HasImplicitSlot`; there is no blocking acquire here, and correctness depends on never double-releasing the implicit slot.
