# Research: sources/linux/tools/perf/util/bpf_skel/perf_version.h

## Purpose
Embeds the perf build version string into BPF object rodata for metadata tests.

## Important APIs/data structures
- `bpf_metadata_perf_version[]` is a `SEC(".rodata")` constant initialized from `PERF_VERSION`.

## Control flow
No runtime control flow; the symbol is compiled into BPF metadata.

## Dependencies
Requires `PERF_VERSION` to be defined by the build rule, plus `vmlinux.h` and BPF helper section macros.

## Integration points
Used by `tests/shell/record_bpf_metadata.sh` to verify BPF metadata generation.

## Risks
Missing `PERF_VERSION` breaks compilation. Metadata tests depend on the symbol name and section.

## Test/build signals
The shell metadata test should find the embedded perf version in the generated BPF object/recording.
