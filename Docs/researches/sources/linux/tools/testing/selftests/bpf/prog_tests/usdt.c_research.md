# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/usdt.c

## Purpose
This file validates USDT probe attachment and argument decoding, including basic and optimized probes, semaphore behavior, SIB addressing argument specs, many-spec probes, and attaching to USDT probes in a helper process reading urandom.

## Important APIs/data structures
The entry point is `test_usdt()`. It uses generated `test_usdt.skel.h` and `test_urandom_usdt.skel.h`, SDT macros with semaphores enabled, local trigger helpers such as `trigger_func()`, `trigger_sib_spec()`, `f100()/f300()/f400()`, instruction scanning via `find_instr()`, and helper process functions `urand_trigger()`/`subtest_urandom_usdt()`.

## Control flow
Basic USDT subtests attach BPF programs, trigger local USDT probes with known arguments, and validate BSS counters/argument captures in optimized and non-optimized modes. Optimized attach tests locate NOP instruction patterns, verify semaphore and patching behavior around optimized USDT sites, trigger probes, and validate counts. Multispec tests generate many probes through macros and validate decoding across dense argument specifications. The urandom subtests attach to USDT probes in the `urandom_read` helper path, optionally using autoattach, trigger the helper, and validate observed counters.

## Dependencies
Dependencies include local `../sdt.h`, generated skeletons, helper binaries/libraries used by the urandom tests, architecture-specific USDT argument syntax for SIB specs, instruction encodings for optimized probes, and libbpf USDT attach support.

## Integration points
The file integrates compile-time SDT probe definitions with libbpf USDT attachment and BPF-side argument decoding. It also bridges local executable probes and external helper-process probes.

## Risks
USDT tests are sensitive to compiler optimization, instruction layout, architecture-specific operand encoding, semaphore symbol resolution, and helper binary availability. Optimized attach validation can fail if expected NOP patterns change. Many-spec tests are broad and can be noisy to diagnose without BPF-side context.

## Test/build signals
Pass requires successful skeleton load/attach, expected BSS counters and argument values for basic/optimized/multispec cases, correct semaphore/patch behavior, and successful urandom helper triggering in manual and autoattach modes.
