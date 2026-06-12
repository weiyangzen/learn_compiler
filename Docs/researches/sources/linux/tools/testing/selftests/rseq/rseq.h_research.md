# Research: sources/linux/tools/testing/selftests/rseq/rseq.h

## Purpose
Provides the common userspace header for restartable sequences selftests. It wraps the rseq ABI, exposes registration helpers, current CPU/node/mm_cid accessors, and routes high-level critical-section operations to architecture-specific inline assembly implementations.

## Important APIs/Data Structures
`enum rseq_mo` selects relaxed versus release memory ordering; `enum rseq_percpu_mode` selects CPU, node, or mm_cid addressing. Key APIs include `rseq_get_abi()`, `rseq_register_current_thread()`, `rseq_unregister_current_thread()`, `rseq_current_cpu()`, `rseq_current_node_id()`, `rseq_current_mm_cid()`, `rseq_prepare_unload()`, and wrappers such as `rseq_cmpeqv_storev()`, `rseq_addv()`, and `rseq_cmpeqv_trymemcpy_storev()`. Injection macros allow fault or delay instrumentation.

## Control Flow
The header resolves the thread-local `struct rseq_abi`, checks kernel feature fields, clears `rseq_cs` before unload, and then forwards each high-level operation through `rseq__*` architecture hooks. Runtime fallback helpers are declared for CPU and NUMA node lookup when rseq state is unavailable.

## Dependencies
Depends on `rseq-abi.h`, `compiler.h`, `rseq-thread-pointer.h`, pthread/signal/sched headers, and one architecture header such as `rseq-x86.h`, `rseq-arm64.h`, or `rseq-riscv.h` selected by preprocessor architecture macros.

## Integration Points
Included by rseq selftest binaries and by architecture-specific tests that need a stable API above raw rseq assembly. It also coordinates with libc behavior because many run scripts disable glibc auto-registration to let these tests own rseq registration.

## Risks
The wrappers are sensitive to ABI layout, TLS access, memory ordering, and architecture-specific assembly contracts. Incorrect feature detection can read unavailable `struct rseq_abi` fields, while failing to clear `rseq_cs` before unload can leave stale critical-section pointers.

## Test/Build Signals
Build success requires a supported architecture header and matching generated/kernel rseq ABI definitions. Runtime signals come from the rseq test programs: registration must succeed or skip cleanly, CPU/node ids must be valid, and injected abort paths must not corrupt data.
