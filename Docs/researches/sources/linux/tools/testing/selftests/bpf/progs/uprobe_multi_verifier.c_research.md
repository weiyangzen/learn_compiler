# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_verifier.c

## Purpose
This verifier test checks allowed return values for `uprobe.session` programs. It confirms that zero and one are accepted and that an out-of-range constant is rejected.

## Important APIs and Data Structures
The three entry points are `uprobe_sesison_return_0`, `_1`, and `_2`. Annotations mark the first two as `__success` and the third as `__failure` with the expected verifier message requiring return value range `[0, 1]`.

## Control Flow
Each program immediately returns a constant. Runtime behavior is irrelevant; verifier return-code validation is the test surface.

## Dependencies
The file depends on uprobe session program type support and `bpf_misc.h` annotation macros.

## Integration Points
The verifier test runner loads each program and compares actual verifier outcomes with the embedded annotations.

## Risks
The function names contain `sesison`, preserving the source spelling. Renaming them can break skeleton expectations if userspace refers to those symbols.

## Test/Build Signals
Expected signals are verifier success for returns 0 and 1, and rejection for return 2 with the annotated message.
