# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf.c

## Purpose

`btf.c` is a broad BPF selftest harness for BTF loading, BTF metadata retrieval, ELF/object BTF integration, map pretty printing, program function/line info, and libbpf BTF deduplication. It builds raw BTF blobs from compact `__u32` fixtures, submits them to the kernel with `bpf_btf_load()`, attaches accepted BTF to maps or programs, and verifies both expected success and expected verifier diagnostics.

The file is intentionally table-driven. Most of its length is fixture data covering valid and invalid BTF kinds, struct/union layouts, arrays, enums and enum64, qualifiers, typedefs, floats, decl/type tags, data sections, function prototypes, map value layouts, program line records, and deduplication edge cases.

## Important APIs and Data Structures

- `struct btf_raw_test`: describes raw BTF load/map-create cases, including encoded types, string section, map key/value type IDs, expected BTF-load errors, expected map-create errors, header offset mutations, and pretty-print metadata.
- `raw_tests[]`: large set of kernel BTF verifier fixtures. Cases cover struct/union layout, member offsets, arrays, forward declarations, typedef/modifier chains, invalid names or offsets, functions, variables/data sections, floats, decl tags, type tags, enum64, and map compatibility.
- `btf_raw_create()`: converts `raw_types[]` plus a string section into a complete BTF blob. It patches `NAME_TBD` and `NAME_NTH()` sentinels into real string offsets and fills `struct btf_header` lengths and section offsets.
- `load_raw_btf()`: wraps `bpf_btf_load()` with optional verifier logging through `btf_log_buf`.
- `struct btf_get_info_test` and `get_info_tests[]`: cover `bpf_btf_get_info_by_fd()`, oversized/truncated user buffers, zeroed tail handling, BTF ID lookup, and map info BTF ID reporting.
- `struct btf_file_test` and `file_tests[]`: exercise libbpf loading of BPF ELF objects with and without BTF key/value metadata.
- Pretty-print fixtures: `struct pprint_mapv`, optional `struct pprint_mapv_int128`, `pprint_test_template[]`, and `pprint_tests_meta[]` define map value layouts and map kinds used to verify `/sys/fs/bpf` BTF pretty-print output.
- `struct prog_info_raw_test`: describes BPF program load cases with BTF function info and line info records, expected verifier errors, dead-code/subprogram accounting, and expected JIT metadata counts.
- `struct btf_dedup_test` and `dedup_tests[]`: compare libbpf `btf__dedup()` output against expected raw BTF for string cleanup, duplicate type merging, forward-resolution, hash-collision forcing, type tags, decl tags, enum64, and standalone forward declarations.

## Control flow

`test_btf()` is the file-level entry point. It derives `always_log` from test verbosity, then runs raw BTF cases, BTF-info cases, ELF file cases, program info cases, dedup cases, and finally pretty-print cases.

Raw BTF tests enter `do_test_raw()`. For each `raw_tests[]` row, the helper creates a raw BTF blob, applies any requested header mutations, loads it into the kernel, checks success/error state and expected verifier log substrings, and optionally creates a BPF map with the loaded BTF key/value type IDs. File descriptors and allocated blobs are released on all exits.

Info tests enter `do_test_get_info()`. Standard rows load raw BTF and copy it back with `bpf_btf_get_info_by_fd()`, checking returned ID, returned size, copied byte count, and untouched bytes beyond the caller's buffer. Special rows call `test_big_btf_info()` for oversized `struct bpf_btf_info` tail behavior and `test_btf_id()` for BTF ID lookup and map-info propagation.

`do_test_file()` parses each listed object with `btf__parse_elf()`, loads it through libbpf as a tracepoint program, checks map BTF key/value IDs, and, when `.BTF.ext` exists, reads `struct bpf_func_info` back from `bpf_prog_get_info_by_fd()` and validates function names through kernel-loaded BTF.

Pretty-print tests use `test_pprint()` to combine BTF templates with multiple map kinds. `do_test_pprint()` loads BTF, creates and pins a map under `/sys/fs/bpf`, populates deterministic values for regular or per-CPU storage, reads the pinned map's text output, and compares every emitted line with `get_pprint_expected_line()`.

Program info tests enter `do_test_info_raw()`. The helper loads BTF, patches line-info string placeholders with `patch_name_tbd()`, calls `BPF_PROG_LOAD` directly, verifies expected program-load errors, and then checks returned function info through `test_get_finfo()` and source/JIT line info through `test_get_linfo()`.

Dedup tests enter `do_test_dedup()`. The helper builds input and expected BTF objects with `btf__new()`, runs `btf__dedup()` on the input, compares raw data size and string contents, compares type counts, and then checks each type's kind, info field, size/type field, and encoded record size through `btf_type_size()`.

## Dependencies

The file depends on Linux UAPI BPF/BTF definitions, libbpf's BTF and object APIs, ELF parsing support, the BPF syscall wrapper APIs, and the BPF selftest framework. Key includes are `<linux/bpf.h>`, `<linux/btf.h>`, `<bpf/bpf.h>`, `<bpf/libbpf.h>`, `<bpf/btf.h>`, `../test_btf.h`, `bpf_util.h`, and `test_progs.h`.

Runtime dependencies include a kernel with BPF and BTF support, permission to load BPF programs/maps, bpffs mounted at `/sys/fs/bpf` for pretty-print tests, test BPF object files such as `test_btf_newkv.bpf.o` and `test_btf_nokv.bpf.o`, and optional JIT availability for JIT line-info assertions. Optional `__int128` pretty-print coverage is gated by compiler support for `__SIZEOF_INT128__`.

## Integration points

- Kernel BTF verifier: raw fixtures directly exercise `BPF_BTF_LOAD` acceptance, rejection, and diagnostic text.
- BPF map creation: accepted BTF is attached to maps through `bpf_map_create_opts.btf_fd`, `btf_key_type_id`, and `btf_value_type_id`.
- BPF object loading: `do_test_file()` validates libbpf ELF parsing, legacy map-definition handling, BTF key/value discovery, and `.BTF.ext` function metadata loading.
- Program metadata APIs: `do_test_info_raw()` integrates BTF with `BPF_PROG_LOAD`, `struct bpf_func_info`, `struct bpf_line_info`, `bpf_prog_get_info_by_fd()`, JIT ksym arrays, and JIT function lengths.
- bpffs map display: pretty-print tests depend on pinned map rendering under `/sys/fs/bpf` and compare BTF-formatted text output for scalar, enum, union, array, bitfield, per-CPU, and optional int128 values.
- libbpf dedup engine: `do_test_dedup()` is a userspace regression suite for `btf__dedup()` behavior independent of kernel BTF loading.

## Risks

- Fixture readability is low because many expectations are encoded as raw `__u32` BTF records. Small index, offset, or string-order mistakes can silently change what a case tests.
- Many tests match verifier or pretty-printer strings exactly. Legitimate kernel diagnostic or formatting changes can break the test even when semantics remain correct.
- `btf_raw_create()` relies on `NAME_TBD` consumption order and `NAME_NTH()` indices matching the string section. Any fixture edit must keep those contracts aligned.
- Pretty-print coverage mutates shared template rows before running cases. New cases must avoid leaking map type, map name, ordered/lossless, or per-CPU state between iterations.
- Program info and JIT checks are sensitive to verifier dead-code elimination, subprogram pruning, JIT enablement, record sizes, and architecture-specific instruction/JIT behavior.
- Several paths require system state outside the file: bpffs, kernel config, BPF privileges, object files in the selftest build tree, and kernel support for newer BTF kinds such as enum64 and type tags.
- Dedup comparisons do not byte-compare all type payload bytes directly; they compare structural fields and record sizes plus strings. A malformed payload that preserves those high-level fields could require more targeted assertions.

## Test and Build Signals

- Build signal: this file should compile as part of `tools/testing/selftests/bpf` with libbpf, libelf, BPF UAPI headers, and generated test objects available.
- Runtime signal: `test_progs -t btf` should enumerate all subtests from `raw_tests[]`, `get_info_tests[]`, `file_tests[]`, `info_raw_tests[]`, `dedup_tests[]`, and `test_pprint()` without unexpected `CHECK()` or `ASSERT_*` failures.
- Verifier signal: expected negative cases should fail BTF or program load with the configured `err_str` present in `btf_log_buf`.
- Kernel API signal: BTF info copies should preserve IDs, sizes, truncation behavior, zero-tail rules, and BTF ID lookup through `bpf_btf_get_fd_by_id()`.
- Map signal: maps created with BTF metadata should report matching BTF IDs and key/value type IDs through `bpf_map_get_info_by_fd()`.
- Pretty-print signal: pinned map output should match generated expected lines for ordered maps, hash maps, LRU-lossy maps, per-CPU maps, bitfields, unions, arrays, enums, and optional int128 fields.
- Program metadata signal: function info and line info returned by `bpf_prog_get_info_by_fd()` should match expected live subprograms and line records after verifier dead-code removal.
- Dedup signal: `btf__dedup()` output should have expected string table contents, type count, type kinds, `info` fields, and `size` or referenced type fields for every dedup fixture.
