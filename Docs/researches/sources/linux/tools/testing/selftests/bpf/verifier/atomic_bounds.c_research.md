# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_bounds.c

## Purpose
`verifier/atomic_bounds.c` contributes a verifier testcase for scalar bounds propagation after `atomic_fetch_add`. It verifies that the verifier can use the known old memory value returned into a register to prove an apparent infinite loop is unreachable.

## Important APIs/data structures
The file is a verifier testcase fragment included into `struct bpf_test tests[]`. It defines one entry with `.descr = "BPF_ATOMIC bounds propagation, mem->reg"`, raw BPF instructions, privileged `.result = ACCEPT`, unprivileged `.result_unpriv = REJECT`, and `.errstr_unpriv = "back-edge"`.

## Control flow
The program writes zero to a stack slot via register store, performs `BPF_ATOMIC_OP(BPF_DW, BPF_ADD | BPF_FETCH, ...)` adding one and returning the old value into `R1`, then conditionally jumps backward forever if `R1 != 0`. Since the fetched old value is known zero, privileged verification should prove the back edge unreachable and accept the program.

## Dependencies
It depends on the verifier runner's BPF macros and result enums. It is not standalone and must be included by `verifier/tests.h`.

## Integration points
`test_verifier.c` runs this case in privileged and eligible unprivileged modes. It covers verifier scalar range tracking across atomic memory-to-register transfer.

## Risks
The comment notes that immediate stack stores do not mark the stack slot as known zero for this purpose, so changing the initialization sequence can invalidate the test. Unprivileged rejection is expected because the verifier still reports a back-edge for that mode; policy changes can require expected-result updates.

## Test/build signals
Privileged load should print `OK`. Unprivileged mode should reject with a log containing `back-edge`. Any privileged rejection indicates bounds propagation regression.
