# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_endian.c

## Purpose
Validates libbpf BTF endianness conversion by parsing native BTF, serializing it in the opposite byte order, reparsing it, and switching back to native byte order.

## Important APIs/data structures
Uses `enum btf_endianness`, `btf__parse_elf`, `btf__endianness`, `btf__set_endianness`, `btf__raw_data`, `btf__new`, `btf__add_var`, `btf__type_by_id`, `struct btf_header`, and `btf_var`.

## Control flow
The test derives native endianness at compile time, parses `btf_dump_test_case_syntax.bpf.o`, flips the BTF endianness, compares raw serialized data after reparsing, checks swapped and native `BTF_MAGIC`, adds a variable to the original BTF, serializes again, and verifies the new type is readable from swapped BTF.

## Dependencies
Depends on `<byteswap.h>`, libbpf BTF APIs, and the `btf_dump_test_case_syntax.bpf.o` fixture.

## Integration points
Exercises raw BTF serialization/deserialization paths used when BTF is moved between hosts or targets with different byte order.

## Risks
The test assumes the fixture is available and that raw data produced after reparsing is byte-identical. Endianness toggling after mutation is a risk area because cached raw data must be invalidated correctly.

## Test/build signals
Passes when type counts match, raw blobs match in swapped form, header magic is swapped/native as expected, and the added `some_var` has correct name, linkage, and referenced type.
