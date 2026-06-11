# Research: sources/libbpf/src/features.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/features.c`
Purpose: kernel capability probing layer. It loads tiny BPF/BTF test cases and caches whether specific kernel/libbpf-relevant features are supported.

Important symbols/configuration:
- `feat_supported()` is the cached public probe wrapper over `feature_probes[]`.
- `feature_probes[]` maps `enum kern_feature_id` to human-readable descriptions and concrete probe functions.
- Probe helpers cover BPF program/map attributes, BTF kinds (`FLOAT`, `DECL_TAG`, `TYPE_TAG`, `ENUM64`, `LAYOUT`), helpers (`probe_read_kernel`, attach cookie), links (`perf`, multi-uprobe), `prog_bind_map`, module BTF, `uprobe()` syscall, etc.
- Most probes accept `token_fd` and set `BPF_F_TOKEN_FD` when needed, so the same framework works with BPF token-based privilege delegation.

Dependencies:
- Uses libbpf program/map/BTF loaders and raw BPF instruction macros.
- Depends on kernel behavior details and verifier error strings for some feature detection, notably `probe_ldimm64_full_range_off()`.

Integration role:
- Central runtime feature gate for libbpf behavior selection and compatibility fallbacks.

Risks:
- Some probes infer support from specific failure modes or verifier log substrings; that is inherently brittle across kernel behavior changes.
- Negative probe errors are collapsed into “missing” after warning, so transient environmental issues can look like lack of support.
- The cache is process-global by default; mixed privilege/token contexts need explicit cache management.

Study notes:
- This file encodes a lot of practical kernel-ABI knowledge in minimal repro form.
- `probe_uprobe_multi_link()` is a good example of probing not just presence but semantic correctness of a feature.
