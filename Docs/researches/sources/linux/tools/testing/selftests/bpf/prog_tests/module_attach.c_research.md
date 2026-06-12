# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/module_attach.c

## Purpose
Tests attaching BPF programs to symbols and tracepoints in `bpf_testmod`, including raw tracepoints, tp_btf, fentry/fexit/fmod_ret, writable raw tracepoints, explicit attach targets, and module reference retention while links are active.

## Important APIs/data structures
Uses `test_module_attach.skel.h`, `testing_helpers.h`, `BPF_TESTMOD_TEST_FILE`, `trigger_module_test_read`, `trigger_module_test_write`, `try_unload_module`, and arrays `read_tests` and `detach_tests`.

## Control flow
For read-style tests, the host enables one program, optionally sets an attach target, loads/attaches, triggers module read/write paths, and checks BSS size or retval. The writable test sets BSS control fields, reads the test module file, and checks input/output mutation. Detach tests manually attach a link, assert unloading `bpf_testmod` fails while attached, then destroy the link.

## Dependencies
Requires `bpf_testmod` to be available/loaded by the selftest environment, generated skeleton, and module testing helpers.

## Integration points
Exercises BPF tracing attach APIs against module BTF and module tracepoints, including module lifetime pinning through active BPF links.

## Risks
Subtests depend on the external test module and exact exported test symbols. Writable raw tracepoint behavior is sensitive to the test module file interface.

## Test/build signals
Passing signals include successful attach and triggers, expected BSS `sz`/retval values, writable output matching the module-read value, and failed module unload while a BPF link is active.
