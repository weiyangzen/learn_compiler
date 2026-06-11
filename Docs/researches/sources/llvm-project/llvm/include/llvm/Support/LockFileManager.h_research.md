# Research: sources/llvm-project/llvm/include/llvm/Support/LockFileManager.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/LockFileManager.h`
Purpose: file-based advisory coordination using `.lock` files and ownership metadata. Important symbols: `LockFileManager` deriving from `AdvisoryLock`; owner-state variant (`OwnerUnknown`, `OwnedByUs`, `OwnedByAnother`); `tryLock()`, `waitForUnlockFor()`, `unsafeUnlock()`, destructor; helpers `readLockFile()` and `processStillExecuting()`. Dependencies: `SmallString`, `StringRef`, `AdvisoryLock`, `Expected`, `variant`, `optional`, `chrono`. Integration role: cross-process coordination for tools that need coarse-grained exclusive access without OS-native mandatory locking. Risks/study notes: race notes are explicit, especially `unsafeUnlock()` potentially deleting a different lock file if ownership changed; ownership checks depend on hostname/PID heuristics and are only best-effort across hosts/process reuse; destructor-based cleanup is helpful but not sufficient against crashes.
