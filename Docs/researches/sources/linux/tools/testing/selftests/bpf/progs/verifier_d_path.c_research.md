# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_d_path.c

## Purpose
This file tests program-type restrictions for the `bpf_d_path` helper. It confirms the helper is accepted from an allowed fentry site and rejected from a probe target where the helper is not permitted.

## Important APIs/Data Structures
Two naked programs call `bpf_d_path` with stack-backed output storage. One attaches to `fentry/dentry_open`; the other attaches to `fentry/d_path`.

## Control Flow
The accept case prepares a path pointer argument from the fentry context and a buffer on the stack, calls the helper, and returns zero. The reject case constructs a similar call in a disallowed probe context and expects helper availability validation to fail.

## Dependencies
The test depends on BPF helper prototypes, fentry BTF targets for `dentry_open` and `d_path`, and `bpf_misc.h` annotations. It relies on verifier helper allow-list decisions for probe/fentry program contexts.

## Integration Points
The harness validates one successful load and one failure with "helper call is not allowed in probe". The program sections tie helper availability to concrete kernel function attachment points.

## Risks
Kernel-side helper allow lists or target function BTF changes can alter expected behavior. Diagnostic wording around disallowed helpers is a direct test dependency.

## Test/Build Signals
Build requires BTF visibility for the fentry targets. Runtime verifier loading should accept `d_path accept` and reject `d_path reject` before execution.
