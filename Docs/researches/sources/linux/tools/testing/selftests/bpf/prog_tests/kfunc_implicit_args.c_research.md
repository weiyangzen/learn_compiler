# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfunc_implicit_args.c

## Purpose
Runs the generated kfunc implicit-argument verifier/runtime test suite. The C file is a harness adapter: the actual kfunc programs and their success or failure annotations are in the generated skeleton, while this file contributes the prog_tests entry point.

## Important APIs/Data Structures
Uses `kfunc_implicit_args.skel.h` and the selftest `RUN_TESTS()` macro. The skeleton packages BPF programs that exercise implicit kfunc argument metadata and the loader expectations used by the generated-test framework.

## Control Flow
The test delegates directly to `RUN_TESTS(kfunc_implicit_args)`, so setup, program selection, loading, execution, assertion handling, and cleanup are driven by the generated skeleton metadata. There are no local maps, links, or subtest loops in the wrapper.

## Dependencies
Requires the paired BPF source, generated skeleton, and kernel support for the implicit kfunc argument behavior being tested. It also depends on relevant kfunc BTF metadata being available so the verifier can apply implicit argument rules instead of failing earlier due to missing type information.

## Integration Points
Registers kfunc implicit-argument coverage with the prog_tests C runner. It follows the same generated-test convention as other compact kfunc and verifier regression wrappers in this directory.

## Risks
The C wrapper contains no independent assertions; any substantive behavior changes must be reflected in the BPF test definitions. Feature availability changes can turn intended verifier checks into environment failures if generated expectations are not kept current.

## Test/Build Signals
Passing signal is successful completion of the generated `RUN_TESTS` cases. A passing run means each generated implicit-argument case matched its annotated load or runtime expectation under the common selftest harness.
