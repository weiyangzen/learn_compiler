# Research: sources/llvm-project/llvm/include/llvm/Support/Threading.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Threading.h`
Purpose: platform/threading support layer for once semantics, thread-pool strategies, thread naming/priority, affinity, and hardware topology queries. Important symbols include `llvm_is_multithreaded`, `once_flag`, templated `call_once`, `ThreadPoolStrategy`, strategy builders (`hardware_concurrency`, `heavyweight_hardware_concurrency`, `optimal_concurrency`, `jobserver_concurrency`), and OS-thread helpers like `get_threadid`/`set_thread_name`. Dependencies include `llvm-config.h`, optional `std::mutex` vs custom atomics, `BitVector`, and TSan hooks. Integration role: shared policy/config substrate for `ThreadPool` and other multithreaded components. Risks/study notes: `call_once` has two radically different implementations depending on platform; `ThreadPoolStrategy` combines requested count, SMT use, limiting, and jobserver behavior; several APIs return best-effort data that may vary across OSes.
