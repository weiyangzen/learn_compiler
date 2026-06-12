# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/reference_tracking.c

## Purpose
This test iterates all programs in `test_sk_lookup_kern.bpf.o` and verifies reference tracking behavior by loading one program at a time, expecting verifier failure for names prefixed with `err_` and success otherwise.

## Important APIs/data structures
- Uses object name override `ref_track` and `relaxed_maps = true` in `bpf_object_open_opts`.
- `obj_iter` is opened to enumerate program names; a fresh `obj` is opened for each subtest.
- Uses `bpf_program__set_autoload()` to enable only the program under test.

## Control flow
The test opens the object once for enumeration and checks the object name. For each program, it starts a subtest, reopens the object, enables autoload on the named program, and attempts load. If the program name starts with `err_`, libbpf printing is temporarily disabled and load success is inverted into a test error; otherwise load must succeed. Each per-program object is closed before moving on.

## Dependencies
Requires compiled `test_sk_lookup_kern.bpf.o`, libbpf object iteration/autoload APIs, and verifier reference tracking for sk_lookup-style programs.

## Integration points
The harness uses naming convention as the expected-result oracle. It is a broad verifier regression driver for many BPF programs in one object.

## Risks
Renaming programs changes expected behavior if the `err_` prefix convention is not preserved. Suppressing libbpf logs for expected failures can hide useful diagnostics unless a failure occurs.

## Test/build signals
Pass requires enumeration object open/name match, every subtest object open, expected verifier failure for `err_` programs, and successful load for all other programs.
