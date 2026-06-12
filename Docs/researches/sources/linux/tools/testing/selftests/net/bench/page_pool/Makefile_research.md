# Research: sources/linux/tools/testing/selftests/net/bench/page_pool/Makefile

## Purpose
This Makefile builds the `bench_page_pool.ko` kernel module used by the page-pool benchmark selftest.

## Important APIs/Data Structures
It computes `BENCH_PAGE_POOL_SIMPLE_TEST_DIR`, sets `KDIR` to the running kernel build tree by default, controls quiet output through `Q`, and defines Kbuild variables `obj-m += bench_page_pool.o` and `bench_page_pool-y += bench_page_pool_simple.o time_bench.o`.

## Control Flow
The `all` target invokes kernel module build machinery with `make -C $(KDIR) M=$(BENCH_PAGE_POOL_SIMPLE_TEST_DIR) modules`. The `clean` target invokes the corresponding kernel clean target.

## Dependencies
It depends on an available kernel build directory, module build support, and the two local C objects. It also assumes the running kernel can load the resulting module for the shell test.

## Integration Points
The parent bench Makefile references this directory through `TEST_GEN_MODS_DIR`. The shell runner expects the resulting module at `./page_pool/bench_page_pool.ko`.

## Risks
Using `/lib/modules/$(uname -r)/build` may fail if headers for the running kernel are missing. Cross-builds need `KDIR` overridden.

## Test/Build Signals
Build success produces `bench_page_pool.ko`. Runtime success is observed by the parent test script extracting expected benchmark lines from `dmesg`.
