# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/mersenne_twister/requirements/constants.cc

## Purpose
This file is a link-only check for the static specification constants exposed by TR1 alias `std::tr1::mt19937`. It ensures those members are addressable and therefore properly defined for ODR use, not just declared in the header.

## Important APIs/Data Structures
- Concrete type under test: TR1 alias `std::tr1::mt19937`.
- Static members whose addresses are taken: `word_size`, `state_size`, `shift_size`, `mask_bits`, `parameter_a`, `output_u`, `output_s`, `output_b`, `output_t`, `output_c`, `output_l`.
- The test stores the member addresses in `const void*` so the compiler must emit usable definitions.

## Control Flow
- A `test01` function default-constructs the target engine or adaptor specialization.
- The body takes the address of each relevant static member and assigns it to a local pointer.
- No values are inspected; the test passes if the program links successfully and `main` returns normally.

## Dependencies
- Depends only on `<tr1/random>` because this is a linkage/definition test rather than a runtime assertion test.
- Uses the GCC testsuite driver to distinguish link failures from compile failures.

## Integration Points
- Exercises the exact static constant names that user code or other tests may reference by address.
- Covers libstdc++ alias types such as `ranlux3`, `mt19937`, `minstd_rand0`, and `ranlux_base_01` where the public API is a typedef over a template specialization.

## Risks
- It does not verify the numeric values of the constants, only that definitions exist and are linkable.
- A change that keeps the symbols addressable but gives them the wrong values would escape this test.

## Test/Build Signals
- Contains `dg-do link`, so successful compilation is not enough; the test is specifically about link-time viability.
- No `VERIFY` calls appear because address-taking is the actual assertion.
