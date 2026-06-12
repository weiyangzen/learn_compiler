# Research: sources/linux/tools/testing/selftests/sched_ext/maybe_null.bpf.c

## Purpose
Positive BPF verifier test for sched_ext callbacks whose task arguments may be nullable in some callback contexts.

## Important APIs/Data Structures
Defines `maybe_null_running`, `maybe_null_success_dispatch`, `maybe_null_success_yield`, and struct_ops `maybe_null_success`.

## Control Flow
The callbacks accept task pointers in contexts where verifier nullability rules matter. The success variant handles dispatch/yield shapes expected to load correctly.

## Dependencies
Depends on sched_ext BPF type annotations and verifier understanding of nullable task arguments.

## Integration Points
Paired with `maybe_null.c`, which also loads failing variants to verify the verifier rejects unsafe dereference forms.

## Risks
This is tightly coupled to BPF verifier semantics; kernel annotation changes can alter expected load results.

## Test/Build Signals
Build/load success of this file is the positive signal; companion negative skeletons should fail to load.
