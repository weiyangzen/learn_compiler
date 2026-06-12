# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-7.c

## Purpose
Confirms that an explicit `vector_length(128)` with an unspecified worker count still permits a backend-chosen worker count while preserving arithmetic correctness.

## Important APIs/Data Structures
Uses the same nested worker/vector loop pattern and standard global arrays as the neighboring tests. Observability comes from the offload tree dump and a regex over `GOMP_DEBUG` output that allows a worker-count range.

## Control Flow
`main` initializes arrays, executes the kernel, and validates `c[i] = a[i] + b[i]`. The harness then checks that the compiler emitted `oacc function (1, 0, 128)` and that the runtime chose between one and eight workers.

## Dependencies
NVIDIA OpenACC target, offload dump emission, and `GOMP_DEBUG=1`. It relies on backend freedom to select a worker count in a bounded range.

## Integration Points
Targets the handoff where compiler metadata leaves worker count open and the runtime or plugin chooses a hardware-appropriate value. This makes it a policy/regression test for launch heuristics.

## Risks
The acceptable worker-count range is hardcoded and could become stale if heuristics evolve. Like similar tests, it depends on debug-string stability in addition to semantics.

## Test/Build Signals
Pass conditions are correct host-visible results, a dump record showing unspecified workers, and debug output matching `workers=[1-8], vectors=128`.
