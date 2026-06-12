# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_helper_access_var_len.c

## Purpose
This suite tests helper access to variable-length memory regions. It covers stack, map, adjusted map, nullable memory pointers, packet pointers, and leak prevention when helper sizes can vary.

## Important APIs/Data Structures
It defines `struct test_val`, two hash maps with 48-byte and 8-byte values, and a ring buffer map. Helpers exercised include `bpf_trace_printk`, `bpf_ringbuf_output`, and helpers with `ARG_PTR_TO_MEM_OR_NULL` or regular memory pointer requirements.

## Control Flow
Programs compute variable sizes through bitwise masks, signed and unsigned comparisons, or random-looking bounds, then pass stack or map pointers plus sizes to helpers. Accepted cases prove both minimum and maximum bounds; rejected cases omit max/min checks, include negative sizes, exceed value size, or pass NULL with non-zero size.

## Dependencies
It depends on helper argument metadata for variable memory sizes, verifier scalar bounds, stack initialization tracking, map-value range checking, and packet pointer validation. The source uses naked assembly and `bpf_misc.h` annotations.

## Integration Points
The selftest harness validates both privileged and unprivileged outcomes for leak-sensitive stack paths. Ringbuf and trace-printk helper calls serve as concrete consumers of variable-length memory arguments.

## Risks
Variable-size memory validation is prone to off-by-one and signedness regressions. Several tests depend on uninitialized stack leak checks, so verifier changes to stack liveness or privilege policy can alter expected results.

## Test/Build Signals
Expected signals include accepted bounded stack/map helper accesses, rejected out-of-bounds and negative-size cases, allowed zero-size accesses for valid pointer categories, and unprivileged rejections where stack contents could leak.
