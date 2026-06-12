# Research: sources/linux/drivers/acpi/apei/Makefile

## Purpose
This Makefile defines how the Linux APEI subsystem is assembled from individual source files under different Kconfig selections. It is the build-graph counterpart to `Kconfig`, translating feature symbols into linked objects and special-case compiler behavior.

## Important APIs/Data Structures
There are no runtime APIs here. The important build mappings are `obj-$(CONFIG_ACPI_APEI) += apei.o`, `obj-$(CONFIG_ACPI_APEI_GHES) += ghes.o`, `obj-$(CONFIG_ACPI_APEI_PCIEAER) += ghes_helpers.o`, `obj-$(CONFIG_ACPI_APEI_EINJ) += einj.o`, `obj-$(CONFIG_ACPI_APEI_ERST_DEBUG) += erst-dbg.o`, and `obj-$(CONFIG_ACPI_APEI_GHES_NVIDIA) += ghes-nvidia.o`. Composite objects are `apei-y := apei-base.o hest.o erst.o bert.o` and `einj-y := einj-core.o` plus optional `einj-cxl.o`.

## Control Flow
The file is declarative: if a config symbol is enabled, the corresponding object or composite object is included in the build. The one nontrivial path is a conditional that disables KASAN instrumentation for `ghes.o` on compile-test clang builds prior to version 18 because of stack blowout risk.

## Dependencies
This file depends on the config symbols defined in `Kconfig` and on standard kernel Makefile conditionals such as `CONFIG_COMPILE_TEST`, `CONFIG_CC_IS_CLANG`, and `clang-min-version`. It also assumes the listed source files implement the expected composite modules.

## Integration Points
The Makefile is where APEI base support, GHES, EINJ, BERT, HEST, ERST, vendor handlers, and helper code become actual linked kernel objects. The composite `apei.o` grouping shows that `apei-base.c` and `bert.c` are not standalone outputs; they are part of the base APEI object when `CONFIG_ACPI_APEI` is enabled.

## Risks
Incorrect object composition here would manifest as missing symbols, dead code, or unsupported feature combinations despite valid Kconfig selections. The `ghes.o` KASAN suppression is especially sensitive because it encodes a toolchain-specific workaround rather than a functional dependency.

## Test/Build Signals
Build validation should confirm the right object lists for different config matrices and verify that the clang/KASAN conditional toggles `KASAN_SANITIZE_ghes.o := n` only on the intended toolchain range. Link-time success for `apei.o` and `einj.o` is the direct signal that these mappings are consistent.
