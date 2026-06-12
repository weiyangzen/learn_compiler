# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_value_illegal_alu.c

## Purpose
This verifier fixture rejects illegal ALU operations on map pointers, map value pointers, flow-key pointers, and raw ALU instructions with reserved offset fields.

## Important APIs/Data Structures
It defines `struct test_val` and `map_hash_48b`. Most tests operate on the result of `bpf_map_lookup_elem`. `DEFINE_BAD_OFFSET_TEST` emits raw BPF instructions with `BPF_RAW_INSN` to validate reserved-field rejection for arithmetic opcodes.

## Control Flow
The map-value tests perform lookup, null check, then apply disallowed pointer operations such as bitwise `&=`, 32-bit pointer arithmetic, division, endian conversion, atomic stack modification of a spilled pointer, or negation of a map pointer. The flow dissector case derives `flow_keys` from `struct __sk_buff` and adds a variable offset. The macro-generated cases execute a raw ALU instruction before exit.

## Dependencies
Dependencies include `<linux/bpf.h>`, kernel filter instruction macros, `bpf_misc.h`, `bpf_get_prandom_u32`, `bpf_map_lookup_elem`, `struct __sk_buff`, and flow dissector context semantics.

## Integration Points
The file integrates with verifier selftests through annotated `socket` and `flow_dissector` programs. It validates both high-level pointer arithmetic diagnostics and low-level instruction decoder checks.

## Risks
Reserved-field validation and pointer arithmetic errors can change wording independently. The raw instruction tests also assume exact opcode encoding behavior from `../../../include/linux/filter.h`.

## Test/Build Signals
Expected signal is compile success with every program failing BPF load for the annotated reason. Any accepted load would indicate an arithmetic verifier hole or instruction validation regression.
