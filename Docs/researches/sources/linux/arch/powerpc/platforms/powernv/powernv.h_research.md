# Research: sources/linux/arch/powerpc/platforms/powernv/powernv.h

## Purpose
`powernv.h` is a small internal coordination header for PowerNV platform code. It bridges generic architecture code to PowerNV-specific implementations and collects local prototypes used within this platform directory.

## Important APIs/Data Structures
- Conditional prototypes/stubs for `pnv_smp_init()`, `pnv_pci_init()`, and `pnv_pci_shutdown()` based on `CONFIG_SMP` and `CONFIG_PCI`.
- Fatal platform helper prototype `pnv_platform_error_reboot()`.
- OPAL event helper declarations `opal_handle_events()`, `opal_have_pending_events()`, and `opal_event_shutdown()`.
- Memory console helpers `memcons_copy()`, `memcons_get_size()`, and `memcons_init()`.

## Control Flow
- No runtime logic; this header only shapes cross-file linkage and optional feature stubbing.

## Dependencies
- Includes public `asm/powernv.h` for broader platform declarations.
- References `struct device_node`, `struct pt_regs`, and `struct pci_dev` through included or forward-declared types.

## Integration Points
- Included by multiple PowerNV implementation files in this directory, notably `opal.c`, `opal-irqchip.c`, and `opal-msglog.c`.
- The inline stubs let callers compile cleanly when PCI or SMP support is disabled.

## Risks
- Because this header supplies fallback inline stubs, accidental inclusion can mask missing feature wiring if call sites do not also check configuration.
- It is easy to underestimate this file, but changes here affect compile-time coupling across the platform.

## Test/Build Signals
- Pure build-time artifact: correctness is reflected in successful conditional compilation of PowerNV sources across kernel configurations.
