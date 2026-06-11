# Research: sources/llvm-project/llvm/lib/Support/Signposts.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/Signposts.cpp`
- Optional Xcode signpost backend for interval annotations, wrapped by `SignpostEmitter` and hidden behind `LLVM_SUPPORT_XCODE_SIGNPOSTS`.
- When enabled, `SignpostEmitterImpl` owns an `os_log_t`, maps object pointers to `os_signpost_id_t` under a `SmartMutex`, and emits begin/end events labeled `"LLVM Timers"`.
- Risks/study notes: the non-Apple or feature-off path compiles to a no-op stub; the pointer-to-signpost cache is never pruned before emitter destruction, so churny identities can accumulate.
