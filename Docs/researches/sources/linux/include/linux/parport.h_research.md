# Research: sources/linux/include/linux/parport.h

## Purpose
Defines the generic Linux parallel-port bus, device, driver, arbitration, IEEE1284, and operation-vector interfaces.

## Important APIs/Data Structures
`struct parport_operations` supplies low-level register, IRQ, direction, state, EPP/ECP, compatibility, nibble, and byte transfer methods. `struct pardevice` models a logical device sharing a port, with preempt/wakeup/IRQ callbacks, saved state, waitqueue, and timeslice fields. `struct parport` models physical or muxed ports with base addresses, IRQ/DMA, device lists, current owner, wait lists, IEEE1284 state, locks, procfs state, and operation vectors. `struct parport_driver` and `struct pardev_cb` describe high-level drivers and device callbacks.

## Control Flow
Low-level drivers register and announce ports, while high-level drivers register to match ports/devices. Devices claim a port with `parport_claim()` or blocking claim, release it with `parport_release()`, and may yield via inline helpers when waiters exist and the timeslice expired. `parport_generic_irq()` dispatches IEEE1284 interrupt handling and the current active device IRQ callback under `cad_lock`.

## Dependencies
Includes jiffies, procfs, spinlocks, wait queues, IRQ returns, semaphores, device model types, ptrace, and UAPI parport definitions.

## Integration Points
Architecture-specific parport drivers provide `parport_operations`; client drivers register `pardevice` instances. Conditional macros dispatch directly to PC helpers when only `CONFIG_PARPORT_PC` is active, otherwise through the ops table.

## Risks
Port ownership is strict: using hardware after release or failing to restore state after preemption can corrupt device communication. Locking around `cad`, wait lists, and muxed physical ports is central. Some device flags are marked deprecated.

## Test/Build Signals
Build signals include PC-only and generic parport configurations. Runtime signals include port registration, driver attach/detach, claim/yield fairness, IEEE1284 negotiation, IRQ dispatch, procfs registration, and mux/daisy selection.
