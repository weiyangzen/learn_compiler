# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfunc_dynptr_param.c

## Purpose
Tests kfuncs that accept dynptr parameters, especially runtime error reporting when calling `bpf_verify_pkcs7_signature()` with null dynptr data.

## Important APIs/Data Structures
Uses `test_kfunc_dynptr_param.skel.h`, a test table of program name to expected runtime error, a temporary libbpf print callback detecting missing kfunc BTF, `bpf_object__find_program_by_name()`, `bpf_program__attach()`, and BSS field `err`.

## Control Flow
The support probe opens and loads the skeleton with a custom libbpf print callback; if the PKCS7 kfunc is absent, the test skips. Each success subtest sets current PID in BSS, loads, attaches the named program, triggers activity through `bpf_prog_get_next_id()`, destroys the link, and checks BSS error. It then also runs generic skeleton tests through `RUN_TESTS`.

## Dependencies
Requires kernel/module BTF exposing `bpf_verify_pkcs7_signature`, dynptr kfunc support, and generated skeleton.

## Integration Points
Connects libbpf extern kfunc resolution, BPF program attachment, and runtime kfunc error observation.

## Risks
The support check parses an exact libbpf diagnostic format. Missing PKCS7 support reduces coverage to a skip.

## Test/Build Signals
Passing signals include support detection, successful load/attach, successful trigger syscall, BSS `err == -EBADMSG`, and `RUN_TESTS(test_kfunc_dynptr_param)` completion.
