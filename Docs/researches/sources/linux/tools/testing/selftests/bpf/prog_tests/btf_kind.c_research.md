# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_kind.c

## Purpose
Tests BTF kind layout metadata encoding and decoding, especially compatibility with unrecognized future BTF kinds described by the BTF layout section.

## Important APIs/data structures
Uses `btf__new_empty_opts`, `btf_new_opts.add_layout`, `struct btf_header`, `struct btf_layout`, `btf__raw_data`, `btf__parse_raw`, `btf__add_int`, `btf__add_typedef`, and raw BTF file writing.

## Control flow
The encoding subtest creates empty BTF with and without layout metadata and validates `layout_off`, `layout_len`, and string/type section placement. The decoding subtest fabricates a type whose kind is `NR_BTF_KINDS`, appends a layout descriptor for that unrecognized kind, writes raw BTF files, and verifies parsing can skip or consume unknown-kind payload according to `info_sz`, `elem_sz`, and vlen.

## Dependencies
Depends on `test_progs.h`, `<bpf/btf.h>`, `<bpf/libbpf.h>`, temporary file creation, and BTF layout-section support.

## Integration points
Validates the layout-section contract shared by kernel BTF format and libbpf parsing for forward-compatible unknown kinds.

## Risks
Raw BTF byte layouts are brittle and can fail if header offsets, layout descriptor size, or unknown-kind skip semantics evolve. Temporary file cleanup is also important because the test writes multiple raw blobs.

## Test/build signals
Pass signals are correct header offsets/lengths, successful `btf__parse_raw` on all fabricated blobs, expected name lookups before and after skipped unknown-kind payload, and cleanup of raw files.
