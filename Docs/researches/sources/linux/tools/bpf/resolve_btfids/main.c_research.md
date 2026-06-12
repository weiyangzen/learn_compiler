# Research: sources/linux/tools/bpf/resolve_btfids/main.c

## Purpose
`main.c` implements the `resolve_btfids` utility. It scans ELF symbols that encode BTF ID requests, resolves them against BTF data, patches the ELF object with numeric IDs, and can emit distilled BTF/BTF-ID artifacts.

## Important APIs/Data Structures
Important structures are `struct btf_id`, `struct object`, `struct kfunc`, and `struct btf2btf_context`. It uses red-black trees for symbol/set tracking, libelf/GELF for ELF access, libbpf BTF APIs, Linux `btf_ids.h`, and subcmd parse-options.

## Control Flow
`main()` parses options such as `--btf`, `--btf_base`, `--fatal_warnings`, `--distill_base`, and `--patch_btfids`. The normal path collects BTF ID symbols from ELF, loads BTF, resolves symbols/sets, patches IDs into ELF sections, and optionally finalizes or dumps BTF. The patch path can patch an existing BTF IDs file into an ELF. BTF-to-BTF support collects kfunc declaration tags, processes implicit arguments, sorts BTF by name, and emits raw BTF or ID data.

## Dependencies
The file depends on libelf, gelf, zlib through libbpf use, libbpf BTF APIs, Linux rbtree helpers, kernel BTF ID symbol naming conventions, and libsubcmd option parsing.

## Integration Points
Kernel build rules invoke this utility to replace placeholder BTF ID records in generated objects. It integrates source ELF metadata, external or embedded BTF files, and kernel BTF ID set conventions.

## Risks
ELF endian handling, section offsets, and symbol sizes must be exact because the tool patches binary data in place. BTF IDs can be missing or ambiguous across base and target BTF files. Kfunc implicit argument handling is sensitive to BTF type layouts and declaration tags. Fatal warning mode changes whether unresolved symbols fail builds.

## Test/Build Signals
Build requires the Makefile's libbpf/libsubcmd/libelf setup. Validation signals include successful kernel or tool builds that use BTF IDs, plus targeted runs with `-v`, `--btf`, `--distill_base`, and `--patch_btfids` on known objects.
