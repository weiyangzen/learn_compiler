# Research: sources/llvm-project/llvm/lib/Support/Unix/Jobserver.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/Jobserver.inc`
- Purpose: Unix-side `JobserverClientImpl` for GNU make-style jobserver coordination via POSIX pipe or FIFO.
- Important symbols/config: `JobserverClientImpl::{JobserverClientImpl,~JobserverClientImpl,tryAcquire,release}`, `JobserverConfig::{PosixPipe,PosixFifo}`, `HasImplicitSlot`, `NumJobs`, `ReadFD`, `WriteFD`.
- Dependencies: POSIX `dup/open/fcntl/read/write/close`; LLVM `SmallVector`, `JobSlot`, `LLVM_DEBUG`, atomics.
- Integration role: lets LLVM tools participate in an inherited build-system token pool instead of oversubscribing parallel work.
- Risks: constructor silently abandons initialization on many setup failures; FIFO mode opens write end lazily, so failed `release()` can effectively lose a token; `NumJobs` is inferred by draining all tokens and asserts `>= 1`.
- Study note: the first acquire always returns the make-provided implicit slot; explicit slots are single-byte tokens round-tripped through the jobserver FD.
