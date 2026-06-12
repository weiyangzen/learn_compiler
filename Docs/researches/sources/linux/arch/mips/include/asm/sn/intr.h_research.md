# Research: sources/linux/arch/mips/include/asm/sn/intr.h

## Purpose
This header defines SGI SN hub-interrupt send/clear macros and enumerates the hard-coded interrupt levels and pending-bit assignments used on the platform.

## Important APIs/Data Structures
The actionable APIs are `LOCAL_HUB_SEND_INTR`, `REMOTE_HUB_SEND_INTR`, `LOCAL_HUB_CLR_INTR`, and `REMOTE_HUB_CLR_INTR`, which write the hub interrupt-pending modifier register and, for clears, force an uncached readback from `PI_INT_PEND0`. The rest of the file is a numeric map of hard-coded interrupt levels and `INT_PEND0`/`INT_PEND1` bit meanings, including reschedule/call-function IRQs, UART, TLB, bridge errors, debug interrupts, and various hub/network/memory error sources.

## Control Flow
The clear macros encode the critical control-flow requirement called out in comments: after clearing a pending interrupt, software must force the write to reach the hub by reading `PI_INT_PEND0`, otherwise interrupts could be lost. Everything else is symbolic routing information for higher-level interrupt code.

## Dependencies
The header assumes `LOCAL_HUB_S`, `LOCAL_HUB_L`, `REMOTE_HUB_S`, and `REMOTE_HUB_L` are defined elsewhere, along with `PI_INT_PEND_MOD` and `PI_INT_PEND0` from the hub PI register definitions. `nasid_t` is also required for the remote-clear helper.

## Integration Points
Low-level IPI code, SGI SN interrupt controller setup, TLB shootdown support, and hardware-error interrupt handling all integrate through these constants. The reschedule and call-function IRQ numbers align conceptually with the generic MIPS SMP IPI constants declared in `asm/smp.h`.

## Risks
Interrupt-level assignments are hardware ABI and must stay aligned with PROM and hub behavior. The explicit readback after clears is easy to overlook if callers reimplement the logic themselves. A mistaken bit assignment or missing flush can produce dropped interrupts or route the wrong hardware event to a handler.

## Test/Build Signals
Build signal: successful compilation of SGI SN interrupt-controller and SMP code. Runtime signals are reliable interrupt delivery and clearing, especially for IPIs and hardware error interrupts where lost events would be obvious and damaging.
