# Research: sources/linux/arch/x86/platform/pvh/head.S

## Purpose
This assembly file is the PVH guest entry path. It establishes minimal segmentation, optional paging/long mode, relocatable page tables, and then transfers control into the normal x86 startup flow with synthesized boot parameters.

## Important APIs/Data Structures
- `pvh_start_xen` is the ELF-advertised PVH entry point.
- Embedded GDT and early stack data provide the minimum CPU environment.
- On x86-64, `pvh_init_top_pgt` and companion L3/L2 tables provide both identity and kernel-high mappings.
- ELF notes advertise the PVH physical entry and relocation information to the hypervisor/loader.

## Control Flow
- 32-bit entry starts with position-independent address discovery, loads a private GDT, stashes `hvm_start_info`, and sets up an early stack.
- 64-bit builds enable PAE and long mode, optionally fix up prebuilt page tables for relocation, switch to the temporary tables, jump into 64-bit mode, call `xen_prepare_pvh`, and then jump to `startup_64` with `pvh_bootparams` in `%rsi`.
- 32-bit builds construct early page tables, call `xen_prepare_pvh`, and then return to the expected non-paged state before jumping to `startup_32`.

## Dependencies
- Depends on `xen_prepare_pvh()` in `enlighten.c`, x86 boot constants, Xen ELF note definitions, and generic startup symbols such as `startup_64`/`startup_32`.

## Integration Points
- This is the architectural handoff layer between PVH hypervisor entry and standard Linux x86 startup code.

## Risks
- The code handles relocation, CR0/CR3/CR4, long-mode transition, and page-table fixups in the earliest boot stage; any bug is fatal and hard to debug.
- It must remain compatible with hypervisor-provided register state and linker-generated ELF notes.

## Test/Build Signals
- Built with `CONFIG_PVH`.
- Correctness is observed through successful PVH guest boot rather than a local test harness.
