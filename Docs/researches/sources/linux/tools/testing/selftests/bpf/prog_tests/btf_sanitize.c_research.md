# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_sanitize.c

## Purpose
Tests libbpf sanitization of BTF layout metadata when the kernel feature cache reports `FEAT_BTF_LAYOUT` as missing.

## Important APIs/data structures
Uses `struct layout_btf`, `struct btf_header`, `struct btf_layout`, raw BTF constants, `struct kern_feature_cache`, `bpf_object_set_feat_cache`, `kernel_supports`, `bpf_object__sanitize_btf`, and `kfree_skb.skel.h`.

## Control flow
The file defines a raw BTF blob with one int type, two layout entries, and a string table. `test_btf_sanitize_layout()` opens the skeleton, creates BTF from the blob, injects a feature cache where only BTF layout is missing, sanitizes the BTF, and checks the layout section is stripped while type and string sections remain coherent.

## Dependencies
Depends on internal libbpf definitions, Linux BTF headers, `../test_btf.h`, and the `kfree_skb` skeleton.

## Integration points
Exercises compatibility behavior for BTF layout extensions in libbpf object sanitization before load.

## Risks
The test relies on exact raw BTF sizes and offsets. Feature-cache ownership is transferred to skeleton destruction, so cleanup order matters.

## Test/build signals
Pass signals are nonzero layout offsets before sanitization, `kernel_supports` reporting layout missing but other features present, successful sanitized BTF creation, zero layout offsets after sanitization, string offset immediately after types, unchanged string length, and reduced raw size.
