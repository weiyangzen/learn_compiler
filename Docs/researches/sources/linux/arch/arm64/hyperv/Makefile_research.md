# Research: sources/linux/arch/arm64/hyperv/Makefile

## Purpose
This Makefile fragment defines the arm64 Hyper-V object list. It tells Kbuild that the Hyper-V support for this architecture consists of the low-level hypercall helpers and the initialization/detection logic.

## Important APIs/Data Structures
- `obj-y := hv_core.o mshyperv.o` is the only substantive declaration.
- `hv_core.o` contains the hypercall and panic-report helpers.
- `mshyperv.o` contains platform detection and initialization code.

## Control Flow
- There is no runtime control flow in the Makefile itself; its role is purely build orchestration.
- The object order also communicates layering: the core hypercall helpers and the higher-level initialization logic are compiled into the built-in arm64 Hyper-V support.

## Dependencies
- Consumed by Kbuild when `arch/arm64/hyperv/` is enabled by configuration.
- Implicitly depends on the rest of the Hyper-V core subsystem under `drivers/hv` and shared headers under `include/asm/mshyperv.h` and `include/hyperv`.

## Integration Points
- Ensures arm64 Hyper-V support links into the kernel image rather than a standalone module in this tree fragment.
- Couples architecture-specific pieces into the generic Hyper-V subsystem initialization path.

## Risks
- If new arm64 Hyper-V source files are added and not listed here, they will silently not build.
- Because this is `obj-y`, these objects are always linked when the directory is included, so config scoping must happen at a higher Kbuild level.

## Test/Build Signals
- Build success is the main signal: if either object fails to compile or link, arm64 Hyper-V support breaks immediately.
- There are no direct runtime tests here; coverage comes from booting as a Hyper-V guest and exercising the dependent subsystem code.
