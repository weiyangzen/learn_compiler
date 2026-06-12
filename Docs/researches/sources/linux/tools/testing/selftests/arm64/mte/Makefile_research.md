# Research: sources/linux/tools/testing/selftests/arm64/mte/Makefile

## Purpose
Build recipe for arm64 Memory Tagging Extension selftests. It discovers C programs in the directory, checks compiler MTE support, and only generates tests when the toolchain can target ARMv8.5-A memtag.

## Important APIs/Data Structures
Sets `CFLAGS += -std=gnu99 -I. -pthread` and `LDFLAGS += -pthread`. `SRCS` includes all local `.c` files except `mte_common_util.c`; `PROGS` derives executable names. `mte_cc_support` is computed differently for GCC and LLVM. `TEST_GEN_PROGS := $(PROGS)` is only set when support is present.

## Control Flow
Make conditionals choose a compiler, run a preprocessing probe with `-march=armv8.5-a+memtag` for GCC, assume clang support under LLVM, emit warnings when unsupported, include `../../lib.mk`, and add shared dependencies `mte_common_util.c mte_helper.S` for generated programs.

## Dependencies
Depends on kselftest `lib.mk`, pthreads, MTE-aware compiler support, and shared MTE helper sources outside this work item.

## Integration Points
Controls whether all listed MTE test programs are built and ensures they link common MTE utility/helper code.

## Risks
The wildcard includes every C test in the directory, so adding helper C files without excluding them could accidentally create executables. Compiler detection is skipped for LLVM based on an assumption.

## Test/Build Signals
Successful build generates `TEST_GEN_PROGS`. Unsupported GCC emits warnings and creates no MTE test programs.
