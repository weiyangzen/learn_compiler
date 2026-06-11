# Research: sources/libbpf/src/libbpf_version.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf_version.h`
- Purpose: compile-time library version constants.
- Important symbols/configuration: `LIBBPF_MAJOR_VERSION 1` and `LIBBPF_MINOR_VERSION 8`.
- Dependencies/integration: consumed by `libbpf_common.h` for deprecation gating and presumably by public version-reporting APIs declared in `libbpf.h`.
- Risks: changing these values affects deprecation macro expansion at compile time, not just runtime reporting.
- Study notes: this header is the source of truth for the current API version in this subset.
