# Research: sources/linux/arch/mips/kernel/rtlx-mt.c

## Purpose
This file adds MIPS MT-specific interrupt and device-registration support for RTLX, the communication channel between Linux and an auxiliary service processor/VPE.

## Important APIs/data structures
- `rtlx_dispatch()`: software-interrupt dispatch hook for APRP/VPE communication.
- `rtlx_interrupt()`: IRQ handler that wakes waiting channel readers/writers.
- `_interrupt_sp()`: helper to poke the service processor via software interrupt.
- Module lifecycle: `rtlx_module_init()` and `rtlx_module_exit()`.
- Shared globals imported from `rtlx.c`: `channel_wqs`, `rtlx_notify`, `aprp_hook`, `rtlx_fops`.

## Control flow
Initialization first verifies MIPS MT support and that a reserved AP/SP TC exists. It registers a character-device major, creates one device node per RTLX channel, initializes wait queues and mutexes, installs start/stop notifications for the service processor, assigns `aprp_hook` to `rtlx_dispatch()` on vectored-interrupt CPUs, and requests the RTLX IRQ. The IRQ handler reenables the software interrupt line and wakes both Linux-side and remote-side wait queues for every channel. `_interrupt_sp()` sends a software interrupt to VPE1 to notify the service processor of new outbound data.

## Dependencies
The file depends on MIPS MT/VPE support, the device model, IRQ APIs, and the common RTLX data structures and file operations defined in `rtlx.c`. It assumes vectored interrupts are available for the APRP hook path.

## Integration points
It is the MT-specific frontend that turns the generic RTLX channel logic into a loadable character device with real interrupt delivery. It ties the common RTLX protocol to VPE notification hooks and Linux device nodes.

## Risks
The code spans device registration, interrupts, and VPE control registers. Failing to reserve the right TCs or using the non-vectored path incorrectly leaves RTLX unavailable. Lost interrupts or wrong software-interrupt masking would stall channel wakeups.

## Test/build signals
Build signals include successful compilation with MIPS MT support. Runtime signals are creation of `rtlx*` device nodes, successful IRQ registration, and working bidirectional wakeups between Linux and the service processor across all configured channels.
