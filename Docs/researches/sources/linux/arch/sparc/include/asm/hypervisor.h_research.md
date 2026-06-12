# Research: sources/linux/arch/sparc/include/asm/hypervisor.h

## Purpose
Defines the sun4v hypervisor ABI used by SPARC64 guests. It documents trap conventions, return/error codes, queue formats, MMU/interrupt/LDC service contracts, and the C prototypes Linux uses to invoke those services.

## Important APIs/Data Structures
- `sun4v_*` entry points cover machine control, CPU lifecycle, MMU TSB programming, interrupt routing, console I/O, service channels, LDC queues, perf counters, MMU statistics, reboot data, and HV API version negotiation.
- Key structs are `hv_tsb_descr`, `hv_fault_status`, `hv_trap_trace_control`, `hv_trap_trace_entry`, `ldc_mtable_entry`, `hv_mmu_statistics`, `hv_ncs_queue_entry`, and helper queue argument structs.
- Constant families define trap numbers, HV error codes, queue IDs, page-size masks, CCB states, interrupt states, and service group/version identifiers.

## Control Flow
Callers prepare arguments in the layout described by the header, trap into the hypervisor, then interpret `%o0` status plus returned values. The header does not implement the traps itself; it standardizes the request/response contract that assembly or low-level wrappers must honor. Several subsystems use a configure/query/update pattern: queue config before queue use, TSB descriptors before MMU activation, interrupt handle translation before enable/state/target updates.

## Dependencies
- Consumed by SPARC64-only code paths.
- Shared with LDC, MMU context, machine-description, and interrupt support.
- Uses standard integer types and non-assembler guards for C-visible structs/prototypes.

## Integration Points
Linux SPARC64 boot, MMU context switching, IRQ construction, logical-domain communication, guest console, watchdog/reset, and performance-monitor support all depend on these definitions. `ldc.h`, `mmu_64.h`, and sun4v interrupt code are direct integration consumers.

## Risks
ABI drift is the main risk: wrong trap IDs, page-size encodings, structure layout, or alignment assumptions would break guest/hypervisor interaction catastrophically. The file also spans many service families, so partial updates can easily desynchronize related constants and prototypes.

## Test/Build Signals
Build signal is broad SPARC64 header consumers compiling cleanly, especially MMU, IRQ, LDC, and PROM/hypervisor code. Runtime signals would be boot on sun4v hardware or emulation, CPU bringup, console I/O, interrupt delivery, and successful LDC queue establishment.
