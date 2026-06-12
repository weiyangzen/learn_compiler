# Research: sources/linux/net/bpf/bpf_dummy_struct_ops.c

## Purpose
`bpf_dummy_struct_ops.c` registers a synthetic `bpf_dummy_ops` struct-ops target for testing BPF struct-ops verifier behavior and trampoline execution. It is not a real networking algorithm; it provides controlled function signatures, nullable pointer behavior, sleepable member checks, and a `BPF_PROG_TEST_RUN` path.

## Important APIs and Data Structures
`struct bpf_dummy_ops_test_args` contains raw user-provided argument slots plus a kernel copy of `struct bpf_dummy_ops_state`. `bpf_dummy_ops_btf` stores the BTF used to resolve dummy type and argument metadata.

`bpf_struct_ops_test_run()` is the main execution API. It checks that the BPF program attaches to the dummy ops struct, copies arguments from user space, validates nullable pointer rules, prepares a trampoline, calls the selected dummy operation, copies mutated state back, and returns the program result.

`bpf_dummy_verifier_ops` delegates regular access validation to tracing BTF context access and implements `btf_struct_access` so only `bpf_dummy_ops_state` writes within bounds are accepted.

`bpf_bpf_dummy_ops` is the registered `struct bpf_struct_ops` descriptor. It names the target, supplies verifier/member callbacks, CFI stubs, and intentionally rejects real registration through `bpf_dummy_reg()`.

## Control Flow
Initialization runs at `late_initcall(bpf_dummy_struct_ops_init)`, which calls `register_bpf_struct_ops()` for `bpf_dummy_ops`.

For test execution, `bpf_struct_ops_test_run()` finds the BTF struct ID for `bpf_dummy_ops`, rejects programs attached to another struct, initializes user arguments, validates null pointer arguments against BTF-derived nullable metadata, allocates trampoline link state, increments the program ref, prepares and protects a trampoline image, calls through the generated image, writes back state, and frees all temporary resources.

Verifier callbacks run before execution. `bpf_dummy_ops_check_member()` permits sleepable programs only on `test_sleepable`, while other ops reject `prog->sleepable`. `bpf_dummy_ops_btf_struct_access()` enforces writes only to the dummy state structure.

## Dependencies
The file depends on BPF verifier internals, BTF type inspection, BPF struct-ops registration, trampoline generation/protection, BPF link lifetime rules, user-copy helpers, and CFI offset handling. It also depends on generated or globally declared dummy types such as `struct bpf_dummy_ops` and `struct bpf_dummy_ops_state`.

## Integration Points
`test_run.c` and syscall dispatch paths can route struct-ops `BPF_PROG_TEST_RUN` requests into `bpf_struct_ops_test_run()`. BPF selftests attach to dummy ops members to verify argument passing, nullable context arguments, sleepable restrictions, state mutation, and return values.

The file is built only with BPF syscall and JIT support, matching its reliance on executable trampolines.

## Risks
User argument validation is deliberately narrow. If BTF nullable metadata, argument offsets, or trampoline calling conventions change, `check_test_run_args()` and `dummy_ops_call_op()` can reject valid tests or allow invalid pointer calls.

Resource lifetime is sensitive around program refs, link refs, trampoline image allocation, and protected executable memory. The dummy registration path intentionally returns `-EOPNOTSUPP`; changing that could expose a fake target as a real operational struct-ops implementation.

## Test and Build Signals
Build requires `CONFIG_BPF_SYSCALL=y` and `CONFIG_BPF_JIT=y`. BPF selftests for struct ops, nullable arguments, sleepable callbacks, and dummy state writes are the primary runtime signal. Kernel verifier logs should show expected rejection when non-nullable pointer args are zero or sleepable programs attach to non-sleepable dummy members.
