# Research: sources/linux/arch/x86/Kconfig.debug

## Purpose
This file groups x86-specific debugging and diagnostic Kconfig options. It controls early printk transports, EFI page-table dumping, low-level entry and NMI self-tests, decoder self-tests, IOMMU debug options, I/O delay policy, boot-parameter exposure, FPU diagnostics, and unwinder selection.

## Important APIs/Data Structures
- Key symbols include `EARLY_PRINTK`, `EARLY_PRINTK_DBGP`, `EARLY_PRINTK_USB_XDBC`, `EFI_PGT_DUMP`, `DEBUG_ENTRY`, `DEBUG_BOOT_PARAMS`, and `X86_DECODER_SELFTEST`.
- The `choice` blocks are important structures here: one selects the I/O delay strategy and another selects the kernel unwinder.
- Unwinder options are `UNWINDER_ORC`, `UNWINDER_FRAME_POINTER`, and `UNWINDER_GUESS`.

## Control Flow
- The file starts by defining early-boot logging capabilities and optional USB debug transports.
- It then adds debugging toggles for EFI mappings, TLB flushing, IOMMU behavior, instruction-decoder testing, and low-level boot/entry diagnostics.
- Mid-file choice logic selects I/O delay semantics used by x86 port-I/O helpers.
- The final choice block selects the architecture’s unwinding implementation and associated build dependencies.

## Dependencies
- Most options depend on generic debug knobs such as `DEBUG_KERNEL`, `DEBUG_FS`, `PCI`, `EFI`, `INSTRUCTION_DECODER`, or `X86_LOCAL_APIC`.
- `UNWINDER_ORC` selects `OBJTOOL`, while `UNWINDER_FRAME_POINTER` selects `FRAME_POINTER` support.
- Some options are gated to `X86_64`, for example `EFI_PGT_DUMP` and `IOMMU_DEBUG`.

## Integration Points
- `EARLY_PRINTK` and related transport symbols affect the boot and compressed-boot sources listed in this task, especially early serial output objects.
- `X86_DECODER_SELFTEST` is consumed by `arch/x86/Makefile`, which runs a post-build self-test when enabled.
- The unwinder choice alters which metadata and tooling paths the architecture build must include.

## Risks
- Debug options often change low-level timing or output behavior; enabling them can hide or expose race conditions in early boot.
- The I/O delay choice can affect compatibility with old hardware, making it more than a purely diagnostic setting.
- Switching unwinders changes both runtime behavior and build dependencies, especially with `OBJTOOL`-backed ORC metadata.

## Test/Build Signals
- Build-time signals include whether ORC metadata generation runs and whether the decoder posttest target is invoked.
- Boot-time signals include visible early printk output and debugfs exposure of boot parameters or device state.
- Negative testing matters here: production-oriented configs should still build cleanly with these options disabled.
