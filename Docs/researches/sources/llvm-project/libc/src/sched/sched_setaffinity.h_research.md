# Research: sources/llvm-project/libc/src/sched/sched_setaffinity.h

## Purpose
This header declares or supports `sched_setaffinity` inside LLVM libc, giving implementation files a private namespaced declaration that matches the public ABI contract.

## Important APIs/Data Structures
- Primary symbols: `sched_setaffinity`.
- Key data structures are `cpu_set_t`, `sched_param`, `pid_t`, `timespec`, and Linux syscall return/errno conventions, depending on the entrypoint.
- Direct includes: `src/__support/macros/config.h`, `hdr/types/cpu_set_t.h`, `hdr/types/pid_t.h`, `hdr/types/size_t.h`.

## Control Flow
- This header has no runtime path; compile-time flow is include-guard entry, dependency inclusion, namespace entry, function declaration, and include-guard exit.

## Dependencies
- Sched files depend on Linux syscall numbers/wrappers, `libc_errno`, public scheduler types, and CPU-set layout helpers.
- Direct include surface: `src/__support/macros/config.h`, `hdr/types/cpu_set_t.h`, `hdr/types/pid_t.h`, `hdr/types/size_t.h`.

## Integration Points
- Included by the corresponding source file and entrypoint declarations so `sched_setaffinity` remains aligned with LLVM libc namespace and public header wiring.

## Risks
- Prototype, include-guard, or namespace drift can break the link between public ABI declarations and private implementation files.
- Kernel differences, cpuset sizes, and syscall return conventions can expose portability or partial-write issues if not tested on Linux builders.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for sched_setaffinity.
- Tests should verify syscall errno mapping, scheduler policy/parameter forwarding, and CPU-set bit/count/zero/set behavior on Linux.
