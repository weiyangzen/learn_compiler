# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_mbx.h

## Purpose
This header is the mailbox interface contract between the Nitrox SR-IOV management layer and the mailbox implementation. It exposes initialization, cleanup, and interrupt-handling entry points without embedding implementation details.

## Important APIs/Data Structures
- `int nitrox_mbox_init(struct nitrox_device *ndev);`
- `void nitrox_mbox_cleanup(struct nitrox_device *ndev);`
- `void nitrox_pf2vf_mbox_handler(struct nitrox_device *ndev);`
- It depends on `struct nitrox_device`, which is provided indirectly through including translation units.

## Control Flow
There is no executable logic in the header. Callers include it to:
1. Set up mailbox state during SR-IOV enable.
2. Tear it down during SR-IOV disable.
3. Route PF mailbox interrupts to the workqueue-backed handler.

## Dependencies
- Depends on the Nitrox device model declared elsewhere, especially `struct nitrox_device`.
- Consumed by `nitrox_sriov.c` and interrupt-related code paths.

## Integration Points
- Bridges `nitrox_sriov.c` to `nitrox_mbx.c`.
- Keeps the mailbox layer optional and separable from the main PF initialization logic.

## Risks
- Because the header only declares functions, correctness depends on all users sharing the same expectations about `struct nitrox_device` lifetime and SR-IOV state.
- Missing direct includes make it sensitive to include ordering in C files.

## Test/Build Signals
- Build signal: a minimal declaration header with no macros or inline logic, so the main check is that callers compile and link against `nitrox_mbx.c`.
- Runtime signal: successful SR-IOV enable/disable and PF mailbox interrupt dispatch imply the prototypes match their implementations.
