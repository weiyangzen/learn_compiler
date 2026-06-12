# Research: sources/linux/arch/x86/kernel/head64.c

## Purpose
Owns the earliest 64-bit C startup logic after the long-mode assembly handoff. It manages temporary page-table growth on early faults, copies and sanitizes boot data, initializes encryption/TDX-sensitive early mappings, and transitions from bootstrap page tables into the generic `start_kernel()` path.

## Important APIs/Data Structures
- `__early_make_pgtable()` and `early_make_pgtable()` allocate missing top-level entries in the temporary early page-table pool for fault-driven mappings.
- `do_early_exception()` is the early exception dispatcher for page faults, SEV `#VC`, TDX `#VE`, and fixup-table handling.
- `x86_64_start_kernel()` is the first C entry point for the BSP in the 64-bit native kernel image.
- `x86_64_start_reservations()` completes subarchitecture setup and calls `start_kernel()` after boot data is in place.
- `early_setup_idt()` installs the pre-`idt_table` IDT and optionally points vectoring at the GHCB-based `#VC` handler.

## Control Flow
Before generic boot code runs, early faults can call `do_early_exception()`, which either lazily maps the faulting kernel address, forwards SEV/TDX virtualization exceptions to their specialized early handlers, or falls back to the extable fixup path. `x86_64_start_kernel()` then resets temporary page tables, adjusts the virtual base for 5-level paging if active, clears `.bss`, initializes SME and KASAN-sensitive structures in the correct order, flushes stale global TLB state, installs early handlers, performs TDX early init, copies and sanitizes boot params and command line, loads BSP microcode, grafts the high kernel mapping into `init_top_pgt`, and hands off to `x86_64_start_reservations()`. That final step reapplies platform quirks and enters `start_kernel()`.

## Dependencies
Depends on early page-table symbols from `head_64.S`, boot-parameter and command-line storage, SME/SEV and TDX early helpers, early IDT assembly loaders, KASAN bring-up, TLB flush helpers, and the architecture-specific exception-fixup path.

## Integration Points
This file is the C control plane for the native 64-bit bootstrap. It sits between the assembly bootstrap in `head_64.S` and the normal architecture initialization run by `start_kernel()`, while also providing the early fault handler that the assembly stubs rely on during that window.

## Risks
Ordering is critical: SME, KASAN, early IDT installation, and boot-data mapping each constrain the next step. A bug here can lead to recursive faults before the final IDT exists or leave decrypted mappings live longer than intended on encrypted-memory systems.

## Test/Build Signals
Build signals are the early-boot-only code paths compiling with 4-level and 5-level paging plus confidential-computing configurations. Runtime signals are successful early fault resolution, correct boot-parameter copying, and reliable entry into `start_kernel()` on plain, SEV, and TDX boots.
