# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/trace_ext.c

## Purpose
This file validates tracing of an extension program: it loads a classifier program, replaces one of its functions with an fentry/freplace extension, then attaches fentry and fexit tracing programs to the replacement function.

## Important APIs/data structures
The entry point is `test_trace_ext()`. It uses generated skeletons `test_pkt_md_access.skel.h`, `test_trace_ext.skel.h`, and `test_trace_ext_tracing.skel.h`. Important APIs include `bpf_program__set_attach_target()`, skeleton load/attach/destroy calls, `bpf_prog_test_run_opts()`, and BSS counters `ext_called`, `fentry_called`, and `fexit_called`.

## Control flow
The test loads and attaches `test_pkt_md_access`, opens the extension skeleton, sets `test_pkt_md_access_new` to attach to the original program FD and function name, loads and attaches the extension, then opens the tracing skeleton and sets both fentry and fexit programs to the extension program FD and function name. It runs the original packet program with `pkt_v4`, then checks that the extension ran and that fentry/fexit counts equal the extension call count.

## Dependencies
Dependencies include network packet fixtures from `network_helpers.h`, generated skeletons, freplace support, tracing attach support, and libbpf attach-target APIs.

## Integration points
The file connects three program layers: original classifier, extension/freplace program, and tracing programs targeting the extension. It exercises attach-target metadata and BTF-based function naming across those layers.

## Risks
The test is sensitive to attach-target names and program FDs. A failure in the base program prevents all later layers. Error logs are printed through `libbpf_strerror()` for load failures, but most cleanup is linear and relies on skeleton destroy handling NULLs.

## Test/build signals
Passing signals are successful load/attach of all three skeletons, successful test-run with zero retval, nonzero `ext_called`, and equal fentry/fexit counts.
