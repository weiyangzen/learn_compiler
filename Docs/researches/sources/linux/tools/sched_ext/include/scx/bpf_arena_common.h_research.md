# Research: sources/linux/tools/sched_ext/include/scx/bpf_arena_common.h

## Purpose
This userspace companion header lets code including shared arena-aware types compile outside BPF. It neutralizes BPF arena annotations and provides no-op arena allocation stubs.

## Important APIs/Data Structures
It defines `arena_container_of()`, `__arena`, `__arg_arena`, `cast_kern()`, `cast_user()`, a weak `arena[1]`, `offsetof`, and inline stubs for `bpf_arena_alloc_pages()` and `bpf_arena_free_pages()`.

## Control Flow
There is no runtime control flow beyond stubs returning `NULL` or doing nothing. The header is compile-time adaptation for userspace.

## Dependencies
It includes `<sys/user.h>` to provide `PAGE_SIZE` and depends on standard C type compatibility. It assumes BPF-only arena behavior is not needed in userspace.

## Integration Points
It is included from `common.h`, making userspace scheduler loaders able to include shared sched_ext headers that reference arena qualifiers without requiring BPF compiler support.

## Risks
The arena allocation stubs are intentionally nonfunctional. Userspace code must not treat them as real allocation APIs. The local `offsetof` fallback is minimal.

## Test/Build Signals
Successful userspace compilation of headers containing arena annotations is the main signal. Any attempt to use the allocation stubs for real memory should fail logically by returning `NULL`.
