# Research: sources/linux/arch/alpha/include/asm/machvec.h

## Purpose
`machvec.h` defines the Alpha machine vector, the central runtime dispatch table that lets a generic Alpha kernel route I/O, IRQ, PCI, SMP, and platform lifecycle operations to the active machine implementation.

## Important APIs/data structures
- `struct alpha_machine_vector`: contains cached HAE state, IRQ sizing, RTC and DMA limits, PCI DAC offset, function pointers for PCI TBI, all I/O read/write/map/classify hooks, IRQ handling hooks, SMP/arch init hooks, PCI swizzling/mapping, AGP discovery, vector name, and a small system-specific union.
- Global `extern struct alpha_machine_vector alpha_mv`.
- Runtime environment flags `alpha_using_srm` and `alpha_using_qemu` or their compile-time constants in non-generic builds.

## Control flow
The machine vector itself is data, but it drives much of Alpha runtime control flow: generic I/O wrappers in `asm/io.h` call through its function pointers, platform startup code invokes its init hooks, IRQ code uses its dispatch handlers, and generic kernels consult its runtime values such as `nr_irqs` and `max_asn`.

## Dependencies
- Forward declarations for task, MM, PCI, AGP, RTC, and hose/controller structures.
- Generic Alpha kernel code that fills and consumes the vector.

## Integration points
- Core dependency of `asm/io.h`, DMA sizing, IRQ sizing, MMU context limits, PCI setup, and many generic-Alpha code paths.
- Enables one kernel binary to support many Alpha platforms by late binding hardware operations.

## Risks
- A partially initialized or inconsistent machine vector can break large portions of the system at once.
- The struct layout is effectively ABI between platform setup code and many architecture helpers, so field drift is costly.

## Test/build signals
- Build signal is successful compilation of generic Alpha kernels and platform vector definitions.
- Runtime signals include correct platform dispatch across boot, I/O, IRQ, PCI, and shutdown paths.
