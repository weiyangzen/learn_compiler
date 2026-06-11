# Research: sources/libbpf/src/libbpf_legacy.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf_legacy.h`
- Purpose: compatibility header preserving deprecated/discouraged APIs and pre-1.0 strict-mode concepts so older or 1.0-transitioned applications still compile and link.
- Important symbols/configuration: `enum libbpf_strict_mode` documents historical behavioral toggles such as clean pointer returns, direct error codes, strict SEC naming, no global object list, auto memlock rlimit bumping, and rejection of legacy `SEC("maps")`; `libbpf_set_strict_mode()` remains exported but comments say it has no effect as of 1.0; aliases like `bpf_program__get_type`, `bpf_map__get_pin_path`, `btf__get_raw_data` remain available.
- Dependencies/integration: includes `<linux/bpf.h>` and `libbpf_common.h`; `libbpf.h` includes this header so legacy names remain visible to users by default.
- Risks: callers may assume strict-mode flags still change behavior, but comments here explicitly say they do not. The header intentionally preserves non-ideal naming patterns, so new code should avoid depending on them.
- Study notes: useful for understanding why `libbpf.map` still exports older symbol names and how libbpf maintained source compatibility across the 1.0 transition.
