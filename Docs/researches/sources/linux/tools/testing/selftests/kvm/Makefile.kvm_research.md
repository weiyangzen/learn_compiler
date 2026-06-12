# Research: sources/linux/tools/testing/selftests/kvm/Makefile.kvm

## Purpose
`Makefile.kvm` is the architecture-aware build definition for KVM selftests. It defines shared libkvm objects, per-architecture helper objects, test binary lists, compiler/linker flags, generated arm64 headers, split host/architecture builds, and cleanup rules.

## Important APIs/data structures
Important variables include `LIBKVM`, `LIBKVM_STRING`, `LIBKVM_<arch>`, `TEST_GEN_PROGS_COMMON`, `TEST_GEN_PROGS_<arch>`, `TEST_GEN_PROGS_EXTENDED_<arch>`, `SPLIT_TESTS`, `TEST_GEN_OBJ`, `LIBKVM_OBJS`, and `SPLIT_TEST_GEN_OBJ`. For this work item, arm64 includes `arm64/aarch32_id_regs`, `arm64/arch_timer_edge_cases`, `arm64/at`, `arm64/debug-exceptions`, `arm64/hello_el2`, `arm64/host_sve`, `arm64/hypercalls`, `arm64/external_aborts`, `arm64/page_fault_test`, `arm64/psci_test`, `arm64/sea_to_user`, `arm64/no-vgic`, `arm64/idreg-idst`, `arm64/kvm-uuid`, plus common `access_tracking_perf_test`, split `arch_timer`, and split `get-reg-list`.

## Control flow
The file first lists common and per-architecture library sources, then enumerates test targets per architecture. It includes `../lib.mk` and cgroup library make fragments, configures include paths and flags, derives object/dependency files, creates output directories, and defines pattern rules for normal test binaries, split tests, libkvm C/assembly objects, and freestanding string overrides. For arm64 it also generates architecture headers by invoking the arm64 tools directory when needed.

## Dependencies
It depends on `../../../build/Build.include`, selftests `lib.mk`, cgroup make support, Linux UAPI headers under `usr/include`, tools headers under `tools/include` and `tools/arch/$(ARCH)/include`, architecture-specific libkvm sources, pthreads, `libdl`, and compiler probes for `-no-pie`, s390 pgste, and x86-64-v2.

## Integration points
The parent `Makefile` includes this file after architecture validation. `SPLIT_TESTS` connects generic host files such as `arch_timer.c` and `get-reg-list.c` with per-architecture implementations under `$(ARCH)/`. The object rules link test binaries against `LIBKVM_OBJS` and architecture helpers, making the listed KVM C tests part of standard `make -C tools/testing/selftests/kvm`.

## Risks
Target lists are manually maintained; missing a source means it will not build or install. Split tests require both generic and architecture-specific objects with matching symbols. The arm64 generated-header rule can affect clean output through `EXTRA_CLEAN += $(GEN_HDRS)`. Freestanding string overrides are required to avoid compiler self-recursion for overridden memory functions.

## Test/build signals
Build signals are the generated binaries in `$(OUTPUT)`, dependency `.d` files, libkvm objects, and split-test objects. `make clean` removes generated headers, cscope files, test objects, and lib objects through `EXTRA_CLEAN`.
