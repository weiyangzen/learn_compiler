# Research: sources/linux/arch/parisc/kernel/pdt.c

## Purpose
`pdt.c` implements PA-RISC Page Deallocation Table support. The PDT is firmware-maintained metadata listing physical pages that have experienced correctable or uncorrectable memory errors, and this file imports that information so the kernel can avoid or retire bad memory.

## Important APIs/Data Structures
The core state is `enum pdt_access_type pdt_type`, `struct pdc_mem_retinfo pdt_status`, the polling interval variables, and the page-aligned `pdt_entry[]` array that holds raw firmware entries. Publicly visible hooks are `pdc_pdt_init`, which imports the table during boot, and `arch_report_meminfo`, which appends PDT counters to `/proc/meminfo`. Internal helpers `get_info_pat_new`, `get_info_pat_cell`, and `report_mem_err` adapt different firmware interfaces and decode entry semantics such as permanent versus single-bit errors.

## Control Flow
Boot-time flow starts in `pdc_pdt_init`, which probes firmware in descending feature order: newer PAT-wide calls, older PAT cell-local calls, then legacy PDC calls. If PDT data exists, the function logs summary information, reads current entries, reports each bad address, reserves the affected page with `memblock_reserve`, and increments poisoned-page accounting. Later, `pdt_initcall` starts the `kpdtd` kernel thread unless PDT support was unavailable. That thread sleeps for a long interval when healthy and a shorter interval after errors appear, periodically refreshes firmware state, and when new entries arrive it reports them and either calls `memory_failure` for hard/permanent cases or `soft_offline_page` for softer ones.

## Dependencies
The file depends on PA-RISC firmware interfaces from `<asm/pdc.h>` and `<asm/pdcpat.h>`, on early memory-management facilities such as memblock and poisoned-page accounting, and optionally on `CONFIG_MEMORY_FAILURE`, `CONFIG_PROC_FS`, and `CONFIG_BLK_DEV_INITRD`. PAT-specific readout is gated to 64-bit builds in the actual entry-reading paths.

## Integration Points
This is the main bridge between firmware memory diagnostics and Linux memory error handling. It feeds `/proc/meminfo`, early boot memory reservation, the generic memory-failure/soft-offline machinery, and initrd/kernel-image safety checks. It also uses the current machine's PAT cell number, so its interpretation is tied to broader PA-RISC platform discovery.

## Risks
The biggest risk is trusting firmware-reported addresses and entry counts. The code guards against oversized tables, but wrong PDT contents could reserve good memory or miss bad memory. The split between PAT-wide, PAT-cell, and legacy formats changes address-mask semantics, so decoding bugs would be subtle. When `CONFIG_MEMORY_FAILURE` is disabled, the background thread can only log critical warnings, leaving the system exposed to repeated use of known-bad pages.

## Test/Build Signals
Build signals include successful late-init thread creation and compilation of both PAT and non-PAT branches. Runtime signals are log messages such as the initial PDT summary, `/proc/meminfo` counters, and correct response when firmware reports new faulty pages. Hardware-injected memory-error scenarios are the meaningful test path here; without them, only the absence of warnings on healthy machines and correct boot-time reservation behavior can be observed.
