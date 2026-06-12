# Research: sources/linux/tools/testing/selftests/bpf/bpf_experimental.h

## Purpose
Collects experimental BPF kfunc declarations, type annotations, assertion helpers, loop-control helpers, preemption guards, and context-state helpers for selftests.

## Important APIs/data structures
Defines tags such as `__contains`, object allocation macros, iterator kfunc prototypes, `bpf_throw`, file/path helpers, assertion macros, `cond_break`, `bpf_addr_space_cast`, preemption guard helpers, iterator declarations, workqueue kfuncs, and interrupt/preemption state helpers.

## Control flow
The header is mostly declarations and macros. Compile-time feature branches choose implementations for loop breaking and architecture-specific preempt-count inspection. Assertion macros throw BPF exceptions on failed predicates.

## Dependencies
Includes `vmlinux.h`, `bpf_tracing.h`, `bpf_helpers.h`, and `bpf_core_read.h`; relies on weak kfunc symbols and kconfig externs.

## Integration points
Widely included by advanced BPF selftests needing new or optional kernel features before stable helper wrappers exist.

## Risks
Experimental kfunc availability varies by kernel. Weak declarations mean compile can succeed while runtime load or verifier checks fail if the feature is absent or incompatible.

## Test/build signals
Individual selftests using this header provide feature-specific validation; build success alone does not guarantee all declared kfuncs are available.
