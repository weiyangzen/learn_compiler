# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-ciu2-defs.h

## Purpose
This header is a compact register map for the CIU2 interrupt controller variant. It focuses on per-processor enable, source, summary, and acknowledge registers for IP2/IP3-class interrupt delivery.

## Important APIs/Data Structures
- Address macros such as `CVMX_CIU2_ACK_PPX_IP2`, `CVMX_CIU2_ACK_PPX_IP3`, `CVMX_CIU2_EN_PPX_IP2_*`, `CVMX_CIU2_EN_PPX_IP3_MBOX_*`, `CVMX_CIU2_RAW_PPX_IP2_WRKQ`, `CVMX_CIU2_SRC_PPX_IP2_*`, and `CVMX_CIU2_SUM_PPX_IP*`.
- There are no structures, unions, or functions in this file; it is a pure macro address table.

## Control Flow
No executable control flow is defined here. Consumers decide the sequence: read summary/source registers, clear or acknowledge pending causes, and update write-one-set/write-one-clear enables.

## Dependencies
- Requires `CVMX_ADD_IO_SEG(...)` from the surrounding Octeon CSR framework.
- Encodes per-block address scaling with `((block_id) & 31) * 0x200000ull`.

## Integration Points
- Interrupt-controller implementations use these macros to route work-queue, watchdog, RML, and mailbox events to processor interrupt pins.
- Per-core startup code can gate specific IP2/IP3 sources with the `EN_PPX_*` registers.

## Risks
- Because the file has only raw addresses, all safety and sequencing must be supplied by callers.
- The large block stride means a bad `block_id` silently points at another processor’s register window.
- There is no accompanying union layout here, so callers must already know the bit semantics of the registers they touch.

## Test/Build Signals
- Build validation is simple successful compilation where the macros are referenced.
- Runtime validation comes from interrupt enable/disable, source visibility, and acknowledge behavior on CIU2-based systems.
