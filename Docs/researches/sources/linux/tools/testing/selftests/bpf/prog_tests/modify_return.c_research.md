# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/modify_return.c

## Purpose
Tests fmod_ret behavior together with fentry and fexit programs. It verifies return-value modification and side-effect ordering for successful and error input paths.

## Important APIs/data structures
Uses `modify_return.skel.h`, BSS inputs `input_retval` and `test_pid`, BSS hit/result counters, and `bpf_prog_test_run_opts` on `fmod_ret_test`. Macros split retval into upper side-effect bits and lower signed return bits.

## Control flow
`run_test()` loads and attaches a fresh skeleton, sets input retval and pid, test-runs the fmod_ret program, decodes the composite retval, and checks expected return, side effect, and all fentry/fexit/fmod_ret result markers. `test_modify_return()` runs a success input and a negative `-EINVAL` input.

## Dependencies
Requires tracing modify-return support and the generated skeleton.

## Integration points
Validates interaction of fentry, fexit, and fmod_ret attach types on the same target function.

## Risks
Expected values depend on BPF-side composition of side effects and return codes. Sign handling of the lower 16 bits is intentional through `__s16`.

## Test/build signals
Passing signals are expected decoded return values (`33` and `-EINVAL * 2`), expected side effects (`2` and `0`), and all BSS result flags equal to one.
