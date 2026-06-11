# Research: sources/libbpf/src/bpf_helper_defs.h

Source group: `group-004754-a728809ef301`
Grouped report: `Docs/researches/groups/group-004754-a728809ef301_research.md`

## `sources/libbpf/src/bpf_helper_defs.h`
Purpose: auto-generated ABI header that exposes kernel BPF helper functions to BPF C programs as `static ... (* const helper)(...) = (void *)ID;`. It is the low-level contract layer beneath higher-level convenience headers.

Important symbols/configuration:
- Forward declarations for all helper-related kernel/BPF structs (`__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_dynptr`, `bpf_timer`, etc.) keep the header self-contained without full type definitions.
- `__bpf_fastcall` conditionally maps to `__attribute__((bpf_fastcall))` when supported; visible on some helpers such as `bpf_get_smp_processor_id`.
- Helpers are bound to fixed numeric IDs (`bpf_map_lookup_elem = (void *)1` through `bpf_cgrp_storage_delete = (void *)211` in this excerpt). That numbering is the ABI-sensitive part.
- The comments are effectively embedded reference docs: supported flags, expected context types, return conventions, and helper-specific verifier rules.

Dependencies:
- Requires prior inclusion of type definitions such as `__u32`, `__u64`, `__s64`, `__be16`; `bpf_helpers.h` explicitly warns that users must include `vmlinux.h` or `linux/types.h` first.
- Depends on kernel helper ID stability and on program-type-specific context structs declared elsewhere.

Integration role:
- This is the foundational helper surface consumed by `bpf_helpers.h` and by user BPF programs compiled against libbpf conventions.
- It bridges C source to kernel helper-call instructions without needing libc or ordinary function linking.
- The file spans most major helper families visible here: map operations, packet mutation, checksuming, socket lookup/redirection, tracing/perf output, ring buffer, dynptr, timers, task/cgroup/inode/socket local storage, sysctl, BTF formatting, syncookie, and syscall wrappers.

Risks:
- ABI drift is the central risk: wrong helper ID, wrong signature, or stale generated content would silently miscompile BPF programs.
- Many helpers are context-restricted; comments show that availability depends on program type, kernel config, or runtime object kind. Using the right prototype does not guarantee verifier acceptance.
- Many packet-mutating helpers explicitly invalidate earlier direct-packet-access pointer proofs; callers must revalidate bounds after calls.
- Some helpers return borrowed or referenced kernel objects (`bpf_sk_lookup_*`, `bpf_kptr_xchg`) that must be released or transferred correctly.
- The header is large and mostly declarative, so mistakes often come from misuse rather than implementation bugs in this file itself.

Study notes:
- Read it as an ABI catalogue, not hand-written logic.
- Group helpers mentally by subsystem instead of memorizing the full list.
- The comments often encode verifier requirements and lifecycle rules more usefully than the prototypes alone.
