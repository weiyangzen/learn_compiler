# Research: sources/linux/arch/mips/generic/Kconfig

## Purpose
Defines configuration switches for generic MIPS board support, legacy boot paths, and optional FIT image device-tree payloads.

## Important APIs/Data Structures
Important surface area is mostly declarative content in this file rather than named C entry points.

## Control Flow
Kconfig processes the symbols in file order, applying dependencies, defaults, and selects to shape which generic-board code and FIT payloads enter the build.
Primary symbols declared here are: LEGACY_BOARDS, YAMON_DT_SHIM, LEGACY_BOARD_SEAD3, LEGACY_BOARD_OCELOT, SOC_VCOREIII, MSCC_OCELOT, FIT_IMAGE_FDT_BOSTON, FIT_IMAGE_FDT_MARDUK, FIT_IMAGE_FDT_NI169445, FIT_IMAGE_FDT_XILFPGA, FIT_IMAGE_FDT_OCELOT, FIT_IMAGE_FDT_LUTON.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.
Its integration point is menu configuration and defconfig processing rather than runtime calls.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
