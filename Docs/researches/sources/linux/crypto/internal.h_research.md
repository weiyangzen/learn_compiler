# Research: sources/linux/crypto/internal.h

## Purpose
- Defines internal crypto-core types, globals, and helper prototypes used across the `sources/linux/crypto/` implementation subtree.
- It is the private coordination header for algorithm lookup, larval handling, transform allocation, notifier delivery, proc integration, and reference management.

## Important APIs/Data Structures
- The main data structures are `struct crypto_larval`, which tracks algorithms under test or pending completion, and `struct crypto_type`, which describes a frontend's allocation, reporting, and destroy behavior.
- Important declarations include the global algorithm list and semaphore, boot-selftest helpers, transform creation/allocation functions such as `crypto_alloc_tfm_node()`, larval/test management functions, and inline helpers for refcounting, notifier dispatch, and status checks.

## Control Flow
- The header itself has no runtime body beyond inline helpers, but it defines the call contracts the rest of the crypto core follows when looking up algorithms, creating frontend-specific tfms, or completing probe/test lifecycles.
- Its most visible control-flow effect is around selftest gating: `crypto_boot_test_finished()` becomes either a static-branch query when algapi is built in with selftests or a trivial `true` stub otherwise.

## Dependencies
- Depends on broad kernel infrastructure including refcounts, notifier chains, rwsems, NUMA, procfs, and scheduler helpers.
- Every internal crypto source file that includes it inherits these local declarations instead of going through only public `include/crypto/*` APIs, so changes here ripple widely through the subsystem.

## Integration Points
- Acts as the central private API contract between frontend-specific files like `kpp.c`, hash code, template code, and the core algorithm registry implementation.
- Its `struct crypto_type` abstraction is what lets different crypto frontends share the same allocation and registration machinery while still customizing context sizing, reports, and instance cleanup.

## Risks
- The file is low-level and highly shared; mismatched assumptions here can break many algorithm classes at once, especially around refcounts, larval testing, and transform allocation sizes.
- Because so much logic is only declared here, type drift between declarations and implementations would show up as hard-to-localize build or runtime failures across multiple crypto frontends.

## Test/Build Signals
- The entire crypto subtree building and linking is the primary signal that this header remains coherent.
- Runtime signals come indirectly from successful algorithm lookup, selftest completion, proc reporting, and frontend allocation in the files that consume these declarations.
