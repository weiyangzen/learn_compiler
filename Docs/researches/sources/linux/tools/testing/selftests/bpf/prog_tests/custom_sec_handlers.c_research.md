# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/custom_sec_handlers.c

## Purpose
Tests libbpf custom section handler registration, program type selection, autoload control, load option mutation, and custom attach callbacks.

## Important APIs/data structures
Uses `libbpf_register_prog_handler`, `libbpf_unregister_prog_handler`, `libbpf_prog_handler_opts`, handler cookies, and `test_custom_sec_handlers` skeleton. Callback functions implement setup, prepare-load, and attach policy.

## Control flow
Constructor registers `abc`, `abc/`, and `custom+` handlers. The test registers fallback and kprobe override handlers, opens the skeleton, checks inferred program types/autoload flags, loads and attaches, attempts an unsupported manual attach, triggers programs with `usleep`, and verifies BSS called flags. Destructor unregisters constructor handlers.

## Dependencies
Requires libbpf custom handler support, tracepoint/raw tracepoint availability, generated skeleton, and syscall tracepoints.

## Integration points
Exercises libbpf’s section-name dispatch before skeleton load and attach.

## Risks
Global handler registration can affect other tests if cleanup fails.

## Test/build signals
Success is expected handler IDs, program types, autoload state, attach behavior, and called/not-called BSS flags.
