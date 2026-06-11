# Research: sources/llvm-project/llvm/lib/Support/Unix/Threading.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/Threading.inc`
- Purpose: Unix threading support for thread creation/join/detach, IDs, names, priorities, and host CPU/core discovery.
- Important symbols/config: `llvm_execute_on_thread_impl`, `llvm_thread_*`, `get_threadid`, `set_thread_name`, `get_thread_name`, `set_thread_priority`, `computeHostNumHardwareThreads`, `computeHostNumPhysicalCores`, `get_physical_cores`.
- Dependencies: `pthread`, many OS-specific thread ID/name APIs, Linux/FreeBSD affinity APIs, `/proc/cpuinfo` parsing on x86 Linux.
- Integration role: backend for LLVM’s thread abstraction and scheduler-related introspection.
- Risks: strong platform divergence; `get_cpus()` currently returns `1` and `get_thread_affinity_mask()` is unimplemented with `llvm_unreachable`, so callers must avoid assuming full affinity support here; name truncation keeps suffixes, not prefixes.
- Study note: physical-core counting is heuristic and platform-specific; hardware-thread count and physical-core count are intentionally separate concepts.
