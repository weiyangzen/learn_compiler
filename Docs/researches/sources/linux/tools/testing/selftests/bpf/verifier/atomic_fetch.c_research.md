# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_fetch.c

## Purpose
This file tests atomic fetch operations that return the previous memory value into the source register. It focuses on pointer-leak safety for atomic fetch-and operations, 32-bit fetch restrictions when a pointer-sized stack slot is involved, and a broad matrix of fetch add/and/or/xor/xchg behavior across different source and destination registers.

## Important APIs/Data Structures
The primary macro is `__ATOMIC_FETCH_OP_TEST`, which expands into a verifier test case that stores an initial stack value, performs `BPF_ATOMIC_OP(BPF_DW, op, dst, src, -8)`, checks the fetched old value in the source register, and checks the final memory value. The file also uses map fixups through `.fixup_map_array_48b`, `BPF_LD_MAP_FD`, and `BPF_FUNC_map_lookup_elem`.

## Control Flow
The first four tests build potential address-leak paths from a map pointer stored on the stack and transformed by atomic fetch-and with `-1`. The generated macro tests then run deterministic arithmetic/bitwise updates and exit with distinct failure codes if either fetch or memory-update semantics are wrong.

## Dependencies
The file depends on the verifier test harness for map-array fixups, helper-call encoding, atomic op macros, and privileged/unprivileged expected result handling.

## Integration Points
It connects atomic fetch semantics to stack spill/fill tracking, map value writes after `map_lookup_elem`, and register-state propagation for ordinary registers including `r0`, caller-saved registers, and high-numbered registers.

## Risks
Pointer provenance through fetch results is subtle. A verifier change that treats `BPF_W` fetches like full-width fills, or loses source-register clobber information, can either reject valid scalar cases or permit leaks.

## Test/Build Signals
Expected signals include privileged acceptance for safe 64-bit pointer-preserving cases, unprivileged rejection with `leaking pointer from stack off -8`, and rejection of 32-bit pointer fills with `invalid size of register fill`.
