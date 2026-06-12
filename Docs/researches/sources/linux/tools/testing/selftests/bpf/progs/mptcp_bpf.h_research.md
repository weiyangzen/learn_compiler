# Research: sources/linux/tools/testing/selftests/bpf/progs/mptcp_bpf.h
## Purpose
This file is a focused Linux BPF selftest source for shared MPTCP BPF list traversal macros for subflow iteration. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"bpf_experimental.h"`.
- Key macros/constants: `list_entry(ptr, type, member)					\`, `list_first_entry(ptr, type, member)				\`, `list_next_entry(pos, member)					\`, `list_entry_is_head(pos, head, member)				\`, `list_for_each_entry(pos, head, member)				\`, `mptcp_for_each_subflow(__msk, __subflow)			\`.

## Control Flow
- The file primarily contributes declarations/macros consumed by related BPF objects rather than a standalone control path.

## Dependencies
- Depends on experimental open-coded iterator or kptr helpers.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Included by companion BPF programs rather than loaded as an independent object.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 42 lines.
- SEC sections: none.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: no.
