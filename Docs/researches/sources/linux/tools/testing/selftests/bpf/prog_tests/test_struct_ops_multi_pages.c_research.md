# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_pages.c

## Purpose
This test validates that struct_ops trampoline generation and attachment works when the generated trampolines for one map span more than one memory page.

## Important APIs/data structures
It uses the `struct_ops_multi_pages` skeleton and attaches `skel->maps.multi_pages` with `bpf_map__attach_struct_ops()`.

## Control flow
`test_struct_ops_multi_pages()` starts the `multi_pages` subtest. `do_struct_ops_multi_pages()` opens/loads the skeleton, attaches the struct_ops map, destroys the returned link, and then destroys the skeleton.

## Dependencies
Dependencies include generated skeleton support, kernel struct_ops support, and architecture/kernel trampoline allocation behavior that exercises multi-page layout.

## Integration points
The file directly targets struct_ops map attachment and trampoline allocation in the kernel.

## Risks
The comment notes the size condition is architecture dependent, at least expected on x86. On other architectures the test may still pass but cover a different code path.

## Test/build signals
Pass requires skeleton load and successful struct_ops map attachment without link creation failure.
