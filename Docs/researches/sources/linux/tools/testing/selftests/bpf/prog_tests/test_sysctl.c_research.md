# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_sysctl.c

## Purpose
This large table-driven selftest validates cgroup sysctl BPF programs, covering attach-type validation, read/write allow and deny behavior, context field access, sysctl helper return values, value rewriting, string-to-integer helpers, and object-file loading.

## Important APIs/data structures
`struct sysctl_test` is the core test vector: description, optional instruction fixup index, raw `struct bpf_insn` array, optional `prog_file`, attach type, sysctl path, open mode, seek offset, new/old values, expected result category, and loaded object pointer. Result categories are `LOAD_REJECT`, `ATTACH_REJECT`, `OP_EPERM`, and `SUCCESS`. Helpers load raw instructions with `bpf_prog_load()` or object files with `bpf_prog_test_load()`.

## Control flow
`test_sysctl()` creates and joins cgroup `/foo`, then `run_tests()` iterates the static table. `run_test_case()` builds `/proc/sys/...`, loads a program, attaches it to the cgroup, performs the configured sysctl read or write, compares the observed outcome with the expected result category, detaches, closes objects/fds, and prints pass/fail. `fixup_sysctl_value()` patches `BPF_LD_IMM64` instructions with current sysctl bytes when needed.

## Dependencies
Dependencies include `test_progs.h`, `cgroup_helpers.h`, raw BPF instruction macros, `/proc/sys`, cgroup sysctl attach support, and `test_sysctl_prog.bpf.o` for the C-program cases.

## Integration points
The file integrates verifier load checks, cgroup attachment, helper semantics (`sysctl_get_name`, current/new value helpers, set new value, `strtol`, `strtoul`), and real procfs sysctl access.

## Risks
The table mutates real sysctl write paths and depends on current kernel defaults for fixups. Raw instruction arrays are hard to maintain and endian-sensitive in string constants. The cgroup setup assertion appears unusual because it passes a boolean expression into `ASSERT_OK_FD`.

## Test/build signals
Pass is a zero-failure summary after every table row reports `[PASS]`, with cleanup of cgroup environment at exit.
