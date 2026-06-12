# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_autosize.c

## Purpose
Validates CO-RE autosizing against custom 32-bit-pointer BTF, including same-size, downsize, probed, and signed-load failure behavior.

## Important APIs/data structures
Builds a synthetic `struct test_struct` with `btf__new_empty`, `btf__set_pointer_size`, `btf__add_int`, `btf__add_ptr`, and `btf__add_struct`. Uses `test_core_autosize` skeleton and reads `.bss` into a local `out` struct.

## Control flow
The test writes custom BTF to a temp file, opens the skeleton with `btf_custom_path`, disables `handle_signed`, loads and attaches three programs, sleeps briefly, reads `.bss`, and compares values. It then reloads with signed handling enabled and expects load failure.

## Dependencies
Requires libbpf BTF construction APIs, temp-file access, skeleton generation, and CO-RE relocation support.

## Integration points
Feeds synthetic target BTF into libbpf’s CO-RE relocation path.

## Risks
Hard-coded BTF type IDs and layout assumptions make the test sensitive to BTF construction changes.

## Test/build signals
Success is exact relocated value matching plus expected failure for signed autosize handling.
