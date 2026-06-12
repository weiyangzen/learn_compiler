# Research: sources/linux/arch/s390/include/asm/isc.h

## Purpose
Defines the shared allocation of s390 I/O interruption subclasses (ISCs) and exposes registration hooks for drivers/subsystems that consume them.

## Important APIs/data structures
Exports subclass constants like `IO_SCH_ISC`, `PCI_ISC`, `GAL_ISC`, and `AP_ISC`, plus `isc_register()` and `isc_unregister()`.

## Control flow
There is no logic in the header. Callers choose a documented ISC number and register or unregister their use so the architecture can coordinate the limited priority namespace.

## Dependencies
Only generic type support is required; the real state management is hidden in the implementation.

## Integration points
Used by channel I/O, PCI, crypto/AP, QDIO, and virtualization alert mechanisms. It complements the interrupt-class and mask logic in `asm/irq.h`.

## Risks
The ISC space is small and priority-ordered, so conflicts or ad hoc allocation outside this contract would affect interrupt routing or performance. The header comment explicitly treats this as shared governance across drivers.

## Test/build signals
Signals are mostly integration-level: successful bring-up of subsystems sharing ISCs and correct interrupt delivery priority. Build-time checking is minimal.
