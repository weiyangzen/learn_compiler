# Research: sources/linux/arch/x86/hyperv/hv_apic.c

## Purpose
This file replaces selected APIC operations with Hyper-V enlightened implementations so Linux can use Hyper-V hypercalls/MSRs for IPIs and APIC access.

## Important APIs/Data Structures
- `hv_apic_read()`, `hv_apic_write()`, `hv_apic_icr_read()`, and `hv_apic_icr_write()` provide Hyper-V-backed APIC register access.
- `hv_apic_eoi_write()` implements lazy EOI using the VP assist page.
- `__send_ipi_one()`, `__send_ipi_mask()`, and `__send_ipi_mask_ex()` choose between fast and extended Hyper-V IPI hypercalls.
- `orig_apic` stores the original APIC callbacks for fallback behavior.

## Control Flow
- IPI send helpers validate vector ranges, translate Linux CPUs to Hyper-V VP numbers, and choose either fast 64-bit-mask hypercalls or extended VP-set hypercalls.
- If Hyper-V facilities are unavailable or a mapping cannot be represented, the code falls back to the original APIC methods.
- `hv_apic_init()` installs the enlightened callbacks only when the relevant Hyper-V hint bits are present, and skips the whole path for SNP secure AVIC.
- For APIC access enlightenment, it installs the EOI hook in both xAPIC and x2APIC modes but only replaces read/write/ICR hooks in xAPIC mode.

## Dependencies
- Uses Hyper-V interfaces from `<asm/mshyperv.h>` plus APIC core APIs and tracepoints.
- Depends on per-CPU hypercall input pages and VP assist pages initialized elsewhere.

## Integration Points
- Called from `hyperv_init()` during platform bring-up.
- Hooks into the global APIC callback table with `apic_update_callback()`.
- Works with Hyper-V stimer and VP assist page setup from `hv_init.c`.

## Risks
- CPU-to-VP translation failures force fallback paths and can affect IPI efficiency.
- The code has different behavior for TDX, paravisor, xAPIC, and x2APIC cases; these combinations are easy to regress.
- Lazy EOI depends on VP assist page state being correctly managed on CPU hotplug/offline.

## Test/Build Signals
- Runtime logs announce use of IPI hypercalls and enlightened APIC mode.
- Good signals include successful SMP bring-up, working cross-CPU IPIs, and stable interrupt completion under Hyper-V guests and root partitions.
