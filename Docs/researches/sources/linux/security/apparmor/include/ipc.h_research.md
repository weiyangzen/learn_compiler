# Research: sources/linux/security/apparmor/include/ipc.h

## Purpose
This header declares AppArmor IPC signal mediation. It is the public interface used by task signal hooks to decide whether one labeled subject may send a signal to another labeled target.

## Important APIs/data structures
`SIGUNKNOWN` and `MAXMAPPED_SIG` define the bounded internal signal mapping range used by signal mediation. `aa_may_signal()` takes subject credentials and label, target credentials and label, and the Linux signal number to evaluate send and receive permissions.

## Control flow
The header has no implementation flow, but `aa_may_signal()` is designed as a bidirectional check: the sender must be allowed to send and the target profile must be allowed to receive. The implementation maps Linux signal numbers to AppArmor signal IDs before matching policy.

## Dependencies
It includes Linux scheduler declarations and relies on `struct cred` and `struct aa_label`. The constants mirror those in `signal.h`, while `sig_names.h` supplies name mappings for the implementation.

## Integration points
`lsm.c` calls `aa_may_signal()` from the task kill hook. `ipc.c` implements the function and uses audit operation `OP_SIGNAL`, task permission masks from `task.h`, and policy matching primitives from `policy.h`.

## Risks
The duplicated signal constants in `ipc.h` and `signal.h` must remain consistent. Architecture-specific signal aliases and real-time signal mapping can affect audit readability and policy matching. A unidirectional check would be insufficient because AppArmor models both sender and receiver permissions.

## Test/build signals
Build signals include successful compilation of `ipc.c` and task kill hooks. Runtime signals include correct denials for disallowed signal send/receive, real-time signal audit formatting, and unknown-signal handling.
