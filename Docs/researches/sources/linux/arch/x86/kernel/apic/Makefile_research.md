# Research: sources/linux/arch/x86/kernel/apic/Makefile

## Purpose
This Kbuild file defines which local-APIC and IO-APIC objects are built for x86 and encodes ordering constraints that affect APIC probing behavior.

## Important APIs/Data Structures
- Kbuild variables `obj-y` and `obj-$(CONFIG_...)` are the effective data structures here.
- `KCOV_INSTRUMENT := n` is a policy knob disabling coverage instrumentation for this directory.

## Control Flow
- Always-built pieces are minimal: `hw_nmi.o` is unconditional.
- `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, `CONFIG_PCI_MSI`, and `CONFIG_SMP` append the core APIC, IOAPIC, MSI, and IPI objects.
- On `CONFIG_X86_64`, ordering matters: comments state APIC probe selection depends on listing order, so `apic_numachip.o`, `x2apic_uv_x.o`, `x2apic_savic.o`, `x2apic_phys.o`, `x2apic_cluster.o`, and `apic_flat_64.o` are intentionally arranged.
- The final `probe_$(BITS).o` line is also order-sensitive, especially for 32-bit where it must be listed last.

## Dependencies
- The file depends entirely on Kconfig symbols and the object files in `arch/x86/kernel/apic/`.
- Probe-order comments imply hidden runtime dependencies among the APIC implementation objects.

## Integration Points
- This Makefile is the build-time integration point that decides which APIC backends exist for code such as ACPI MADT parsing and SMP bring-up to call into.
- Disabling KCOV here acknowledges that APIC interrupt timing is nondeterministic relative to syscall-driven coverage collection.

## Risks
- Reordering the object lists can silently change which APIC backend probes first.
- Enabling coverage instrumentation here would produce misleading or unstable coverage data.

## Test/Build Signals
- The Makefile itself is the build signal: successful object selection and link order are its output.
- The explicit comments about probe order and KCOV nondeterminism are the main maintenance cues.
