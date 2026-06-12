# Research: sources/linux/arch/x86/pci/Makefile

## Purpose
This Makefile declares which x86 PCI support objects are built for the kernel and which of them are gated by configuration options. It is the build-time composition point for legacy PCI probing, ACPI integration, direct config-space access, resource fixups, and platform-specific PCI quirks on x86.

## Important APIs/Data Structures
- `obj-y` entries define unconditional objects such as `i386.o`, `init.o`, `fixup.o`, `legacy.o`, `irq.o`, `common.o`, `early.o`, and `bus_numa.o`.
- `obj-$(CONFIG_...)` entries attach optional sources such as `acpi.o`, `direct.o`, `amd_bus.o`, `broadcom_bus.o`, and `ce4100.o` to kernel configuration symbols.
- `ccflags-$(CONFIG_PCI_DEBUG) += -DDEBUG` injects a compile-time debug flag for PCI builds.

## Control Flow
There is no runtime control flow here; the file controls which source files are compiled and linked into the x86 PCI subsystem. Configuration symbols determine whether ACPI-based discovery, MMCONFIG/direct access, AMD and Broadcom bus quirks, or CE4100-specific config-space emulation are present in the final image.

## Dependencies
- Depends on Kconfig symbols such as `CONFIG_PCI_BIOS`, `CONFIG_PCI_MMCONFIG`, `CONFIG_PCI_DIRECT`, `CONFIG_ACPI`, `CONFIG_AMD_NB`, `CONFIG_PCI_CNB20LE_QUIRK`, and `CONFIG_X86_INTEL_CE`.
- Implicitly depends on all referenced `.c` files compiling and exporting the interfaces expected by the rest of the x86 PCI subsystem.

## Integration Points
- Wires the listed PCI source files into the architecture build.
- Controls whether `direct.o` is included as a standalone direct-access provider or as part of MMCONFIG support.
- Enables optional hardware-quirk handlers like `amd_bus.o`, `broadcom_bus.o`, and `ce4100.o`.

## Risks
- Duplicate or conflicting object inclusion decisions can change which low-level access path becomes active at runtime.
- Config-driven omission of one file can strand integration hooks in another file if build dependencies drift.
- The file is a single choke point for debug flag propagation; missing or incorrect flags can reduce observability during PCI bring-up.

## Test/Build Signals
- The strongest signal is whether the expected object files appear in the build for a given `.config`.
- `ccflags-$(CONFIG_PCI_DEBUG)` indicates a supported debug build mode.
- Conditional inclusion of `acpi.o`, `direct.o`, `amd_bus.o`, `broadcom_bus.o`, `bus_numa.o`, `ce4100.o`, `common.o`, and `early.o` shows how the runtime PCI stack is assembled.
