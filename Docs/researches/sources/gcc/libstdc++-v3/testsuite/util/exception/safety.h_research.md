# Research: sources/gcc/libstdc++-v3/testsuite/util/exception/safety.h

## Purpose
This large utility header implements generic exception-safety test scaffolding for libstdc++ containers. It can exercise basic, no-throw, and strong-guarantee expectations under injected allocation/value-operation failures.

## Important APIs/Data Structures
- `setup_base` provides RNG seeding, unique-value generation, container population, and structural comparison.
- `functor_base` defines operation functors for `erase`, `insert`, `emplace`, `push_*`, `pop_*`, `rehash`, `swap`, iterator copying, and assignment, with extensive trait-based specialization.
- `test_base<_Tp>` aliases the relevant functors for a concrete container type.
- `basic_safety<_Tp>` checks for leaks under forced exceptions.
- `generation_prohibited<_Tp>` checks operations that should not allocate/throw under the configured sudden-death model.
- `propagation_consistent<_Tp>` checks strong-guarantee rollback by comparing a test container against a control after injected failures.

## Control Flow
- `setup_base::generate` uses a static `mt19937` seeded optionally from `GLIBCXX_SEED_TEST_RNG`.
- Population helpers build or swap in randomly sized containers.
- `basic_safety::run()` builds a vector of operation functors, then repeatedly raises the allowed throw step until each operation succeeds without leaking tracked allocations.
- `generation_prohibited::run()` turns on always-throwing allocation conditions for operations that should still be safe.
- `propagation_consistent::run()` repeatedly clones a control container, injects a failure at increasing steps, and verifies the test copy still compares equal to the control after each thrown exception.

## Dependencies
- Includes `testsuite_container_traits.h`, `ext/throw_allocator.h`, and standard headers for random generation, I/O, assertions, and functions.
- Depends on `__gnu_cxx::forced_error`, allocator annotation infrastructure, and container trait detection.

## Integration Points
- This is a central testsuite utility used by many exception-safety tests across containers.
- It abstracts container differences such as `erase_after`, `insert_after`, associative `emplace_hint`, and unordered `rehash`.

## Risks
- The file is trait-heavy and assumes the trait matrix in `testsuite_container_traits.h` accurately reflects each tested container.
- Some guarantees are approximated by size/equality comparisons, so subtle state differences that preserve visible order/content may escape detection.
- Randomized sizing means reproducibility depends on the optional environment seed.

## Test/Build Signals
- Diagnostic output prints seed information, functor type names when RTTI is available, and step counts.
- `annotate_base::check()` at the end of `basic_safety` is the main leak-detection gate.
- Logic errors or failed comparisons indicate rollback or consistency regressions.
