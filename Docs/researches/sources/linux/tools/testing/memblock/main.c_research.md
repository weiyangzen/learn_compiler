# Research: sources/linux/tools/testing/memblock/main.c

## Purpose
Entry point for the memblock simulator test binary.

## Important APIs/data structures
Includes test-suite headers for basic, allocation, allocation helper, allocation by node, exact-node allocation, and common argument parsing. Defines `main(int argc, char **argv)`.

## Control flow
`main()` calls `parse_args()`, then runs `memblock_basic_checks()`, `memblock_alloc_checks()`, `memblock_alloc_helpers_checks()`, `memblock_alloc_nid_checks()`, and `memblock_alloc_exact_nid_checks()`, then returns zero.

## Dependencies
Depends on test headers and implementations listed in the Makefile's `TEST_OFILES`, plus common simulator setup.

## Integration points
Built as the `main` target by the memblock Makefile. It is the orchestrator that sequences all simulator test groups.

## Risks
The binary returns zero unconditionally unless a check aborts internally, so failure signaling depends on the test helper implementations. Suite order is fixed and may matter if global memblock state is not reset correctly by each suite.

## Test/build signals
Running the built `tools/testing/memblock/main` should execute all included check groups under sanitizers.
