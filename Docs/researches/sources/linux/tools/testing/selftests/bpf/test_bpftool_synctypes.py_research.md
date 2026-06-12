# Research: sources/linux/tools/testing/selftests/bpf/test_bpftool_synctypes.py

## Purpose
This Python selftest verifies that bpftool's UAPI-derived type names, command help text, RST documentation, and bash completion lists stay synchronized. It compares map types, program attach types, cgroup attach types, per-command options, and common bpftool options across source, documentation, and completion files.

## Important APIs/Data Structures
The script is organized around extractor classes. `BlockParser`, `ArrayParser`, and `InlineListParser` parse C enums, indexed C boolean arrays, help strings, RST type lists, and shell-completion variables. `FileExtractor` provides shared parsing helpers such as `get_enum()`, `get_types_from_array()`, `get_rst_list()`, `get_help_list()`, and `make_enum_map()`. Specialized extractors bind those helpers to bpftool files: `BpfHeaderExtractor`, `MapFileExtractor`, `ProgFileExtractor`, `CgroupFileExtractor`, `MainHeaderFileExtractor`, `Man*Extractor`, and `BashcompExtractor`.

## Control Flow
`main()` parses no operational options beyond argparse help, opens the UAPI BPF header extractor, derives map and attach type text from enum names, and then compares those sets with bpftool help, RST documentation, and bash completion. It normalizes the deprecated cgroup-storage map enum aliases before comparison. `verify()` records any symmetric differences by setting the global `retval`; the process exits with that status.

## Dependencies
The script uses Python `argparse`, `re`, `os`, and `sys`. It depends on path environment variables `BPFTOOL_DIR`, `BPFTOOL_BASHCOMP_DIR`, `BPFTOOL_DOC_DIR`, and `INCLUDE_DIR`, with defaults computed relative to the kernel tree. It reads named bpftool source, documentation, bash completion, and UAPI header files but does not modify them.

## Integration Points
This test integrates with the BPF selftest suite as a source-consistency guard. It catches mismatches introduced when kernel UAPI enums or bpftool commands are extended without corresponding help/documentation/completion updates.

## Risks
The parsers rely on formatting conventions, so harmless formatting changes in bpftool C strings or RST lists can break extraction. The enum-to-text mapping assumes prefixes and lowercase conversion match bpftool spelling, with only two explicit cgroup-storage exceptions. Missing files or custom tree layouts also surface as open/search failures.

## Test/Build Signals
A clean run exits `0` and prints nothing. Any mismatch prints the compared file pair and differing set, then exits `1`. The script is itself the test artifact and requires a kernel source layout with bpftool and headers available.
