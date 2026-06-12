# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/global_data.c

## Purpose
Validates BPF global `.bss`, `.data`, and `.rodata` relocation, string/struct data access, and read-only enforcement for internal rodata maps.

## Important APIs/Data Structures
Uses `test_global_data.bpf.o`, `bpf_prog_test_load()`, `bpf_prog_test_run_opts()`, maps `result_number`, `result_string`, `result_struct`, and internal `.rodata` map aliases. Defines `struct foo` for expected struct values.

## Control Flow
The test loads the sched-cls object, runs it once with `pkt_v4`, then each helper looks up expected keys in result maps and compares numbers, strings, or structs. The rodata helper finds the internal map by both object and ELF section names and verifies update is rejected with `EPERM`.

## Dependencies
Requires network packet fixtures, libbpf object loading, internal global-data map support, and the compiled BPF object.

## Integration Points
Covers libbpf global-data map creation and kernel BPF program relocation results observable through maps.

## Risks
Expected values must stay synchronized with the BPF object. The rodata test assumes internal map naming compatibility for both `test_glo.rodata` and `.rodata`.

## Test/Build Signals
Passing signals include successful object load/run, exact expected values for all map lookups, internal rodata map identity, and failed rodata update with `EPERM`.
