# Research: sources/linux/tools/testing/selftests/mm/page_frag/Makefile

## Purpose
This Makefile builds the `page_frag_test` kernel module used by the page_frag selftest. It delegates compilation to the kernel build system with the page_frag test directory as an external module directory.

## Important APIs/data structures
`PAGE_FRAG_TEST_DIR` resolves the directory containing the Makefile. `KDIR` defaults to the repository kernel root through a relative path or to `$(O)` when an output directory is provided. `MODULES` names `page_frag_test.ko`, and `obj-m += page_frag_test.o` declares the module object.

## Control flow
The `all` target runs `make -C $(KDIR) M=$(PAGE_FRAG_TEST_DIR) modules`. The `clean` target runs the matching kernel build cleanup. `Q` controls command echoing based on `V=1`.

## Dependencies
It depends on a configured Linux kernel build tree, module build support, and the adjacent `page_frag_test.c` source. It assumes the relative path from `tools/testing/selftests/mm/page_frag` to the kernel root.

## Integration points
This file is the build entry point for the page_frag kernel module selftest, unlike most neighboring mm selftests that are userspace binaries.

## Risks
Incorrect `KDIR` or missing kernel configuration will fail module builds. Out-of-tree or separate-output builds must provide `O` or `KDIR` correctly. The `MODULES` variable is informational here; `obj-m` is what the kernel build consumes.

## Test/build signals
Successful `make` produces `page_frag_test.ko`. `make clean` removes module build artifacts through the kernel build system.
