# Research: sources/linux/tools/testing/selftests/net/bench/Makefile

## Purpose
This Makefile is the bench subdirectory entry point. For this subset, it declares the page-pool benchmark module directory and the driver script that loads and reports the benchmark.

## Important APIs/Data Structures
It sets `TEST_GEN_MODS_DIR := page_pool` to build kernel test modules from the `page_pool` subdirectory and appends `test_bench_page_pool.sh` to `TEST_PROGS`.

## Control Flow
The file is declarative. After setting module and script variables, it includes `../../lib.mk`, which handles kselftest build/run/install behavior and module build integration.

## Dependencies
It depends on the kselftest make infrastructure and the page-pool module Makefile. Runtime depends on module insertion permissions and the page-pool benchmark module.

## Integration Points
This file connects `bench/test_bench_page_pool.sh` and `bench/page_pool` module build outputs to the wider networking selftests.

## Risks
Because `TEST_GEN_MODS_DIR` is a kselftest convention, changing it can stop the benchmark module from being built while leaving the script present.

## Test/Build Signals
A successful build should descend into `page_pool` and produce `bench_page_pool.ko`. A successful run executes the script listed in `TEST_PROGS`.
